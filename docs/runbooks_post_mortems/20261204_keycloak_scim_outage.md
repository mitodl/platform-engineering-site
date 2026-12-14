# Keycloak SCIM Production Outage Post-Mortem

## Timeline

### Friday, Dec 4

Symptom: MITx Online users were getting redirected to a blank sign in page from the Open edX instance on new accounts.

**Initial investigation by Nathan:**

- From about 21:30 UTC Dec 3, almost every call to `POST /user_api/v1/account/registration/` from the MITx Online app returned 400. Before that it was about 60 successes per 3 hours with no failures.
- Not our edxapp config: `honor_code: required` and `PLATFORM_NAME` date from 2025, and the LMS ReplicaSet was the same before and after the onset.
- Not an upstream Open edX change: no new image rolled out at the onset.
- Not the MITx Online app: no rollout, and it still sends `honor_code=True`.
- Not Fastly: [mitodl/ol-infrastructure#7339](https://github.com/mitodl/ol-infrastructure/pull/7339), the VCL extraction, was close in time but content-equivalent.
- Not the token callback: edX's calls to the userinfo endpoint kept returning 200.
- That pass ended on a guess about runtime state in the edX DB, which turned out to be wrong.

**Asad Ali found the real cause:**

- The real 400 was "legal name must be a minimum of one character", because `user.name` was empty.
- Keycloak's SCIM push to mitxonline had stopped sending `fullName`. In `substructure/keycloak` `Pulumi.Production.yaml`, the `ol-mitxonline-scim` provider had `user_attributes: []`.
- The suspected trigger (not confirmed) was [mitodl/ol-infrastructure#7320](https://github.com/mitodl/ol-infrastructure/pull/7320), the SCIM attribute paging fix. The first deploy after it would have deleted the undeclared `fullName` mapping.
- About 400 users were affected, and the enrollment repair task had stopped retrying them.

**What Tobias did:**

- Built a backfill script for the mitxonline shell. It reads `fullName` from Keycloak's admin API and saves it as `name`. It then clears name-related edX sync errors, re-runs `repair_faulty_edx_user`, resets enrollment retry counts and re-enrolls.
- The script covers users with blank names created since 21:00 UTC Dec 3. Tobias kept the regex filter rather than switching to `name=""`. It doesn't backfill `emailOptIn`.
- The backfill finished by 5:32pm EST.
- Someone also made a manual fix in the Keycloak UI at 19:58 UTC.
- Tobias merged [mitodl/ol-infrastructure#7371](https://github.com/mitodl/ol-infrastructure/pull/7371) "Map fullName on mitxonline's SCIM providers" that day.

### Monday, Dec 7

- Report: it looked like the problem had come back over the weekend, and the manual Friday setting seemed to be gone.
- Agent finding: the Friday manual fix never took effect, so nothing removed it.
    - *Note from Nathan*: the interface at the time indicated I had saved the field mapping, and there's evidence in the logs the request to update the config was made, so I'm not sure what happened here.
- Payload sizes: Keycloak's `POST /scim/v2/Users` to mitxonline dropped about 30 bytes at the onset on all three outbound IPs. That fits `fullName` leaving the payload. No IP recovered at any point after Friday's edit.
- The Friday edit: a browser PUT to an existing attribute (`KeycloakResourceSchemaAttributes/68236a89-…`). Monday's fix had to POST a new one, so the mapping hadn't existed before.
- No other changes: there were no SCIM admin writes or DELETEs over the weekend. The only other activity was a Pulumi run Friday at 21:39 UTC that just read the config.
- Signups: organic signups were failing again by 21:55 UTC Friday, right after the backfill's own registration calls.

### Resolution

- The permanent fix ([mitodl/ol-infrastructure#7371](https://github.com/mitodl/ol-infrastructure/pull/7371)) was applied to production at 14:46:59 UTC Monday. Payload sizes returned to their pre-incident range, and registrations have succeeded since about 14:50.
- Tobias then re-ran the backfill, which repaired the users created over the weekend. Every affected user has now been covered by one of the two runs.

### Unexplained, but it doesn't affect the fix

Why the manual Friday edit didn't work. Two things would answer it: looking up which attribute `68236a89-…` is in the Keycloak admin UI, and `pulumi stack history` for `substructure.keycloak.Production` (needs AWS creds).

**Follow-on:**
Later on Monday, Nathan used this incident in agent-kit as the reason the PR skill should require functional and smoke-test instructions for infrastructure changes that can affect users.

## External References

Slack threads:

- <https://mitodl.slack.com/archives/C02649X2P1V/p1796412019532259>
- <https://mitodl.slack.com/archives/C02649X2P1V/p1796654225357549>

## Lessons Learned

- We should have created a Rootly Incident
- Don't manually enter/click-ops critical configuration
- Create consistent data and configurations across environments
- When codifying previously manually created configurations always use production
- Rigorous testing of the subsystems being changed - automation is the ideal
- Agent generated testing instructions in PRs are often garbage without care from the human to make them less so.

## Action Items

- Add a test that exercises the new account journey to the end to end testing canary pipeline - [pdpinch@mit.edu](mailto:pdpinch@mit.edu)
- There was no alerting during the outage - need more nuanced alerting for this class of failure mode as well as necessary monitoring. "Belt and suspenders".
- We need better mechanisms for signposting PRs that require greater than normal levels of review, testing, and general care (Witan code, pre-commit checks? Optibot!)
- Tweak optibot to signpost critical path reviews requiring more care (first on the list: Keycloak SCIM)
