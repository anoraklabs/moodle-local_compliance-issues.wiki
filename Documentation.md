# Compliance (local_compliance)

Time-bound compliance certification for Moodle: an assessor works through a checklist about a user, signs it off, and the
user is compliant until the certification expires.

Compliance is a site-wide layer that sits outside courses and categories. Administrators build reusable checklist
templates (fire safety, manual handling, induction and so on). An assessor opens a user's compliance dashboard, assigns a
template and works through it: ticking items, answering Yes / No questions, adding notes and uploading supporting
evidence. Once every required item is complete the assessor signs it off, and the user is certified. Certifications
expire automatically after each template's validity period, with an optional reminder beforehand, and renewal is a
deliberate new assessment started by the assessor.

<!-- TODO (Phase 11): add screenshots of the completion screen, a user's dashboard and the template builder, e.g.
![Completion screen](docs/screenshots/completion.png) -->

## Features

- **Versioned checklist templates.** Templates are edited as drafts and published. Publishing a new version never
  changes certifications already signed off: each record stays pinned to the version it was assessed against, and
  assessments already in progress finish on the version they started.
- **Two question types.** Checkbox, and Yes / No with optional N/A. A required item answered No blocks sign-off, so a
  failed check is recorded explicitly rather than left unticked.
- **Optional sections**, each with a heading and description, and drag-and-drop question ordering (with keyboard
  accessible Move up / Move down buttons).
- **Autosaving completion screen.** Each item, note and overall comment saves as soon as it changes, so an assessment can
  be completed gradually over days or weeks. Every item records who signed it and when.
- **Record-level supporting evidence** through Moodle's standard file manager, with site-wide limits on file types,
  file count and file size. Evidence is optional and never blocks sign-off.
- **Sign-off with an optional backdated certification date**, for assessments observed before they were entered.
- **Expiry per template**: either after a period (weeks or months, calendar-accurate) or permanent, for one-off
  requirements such as an induction that never needs redoing.
- **Renewal without a gap.** A Retake starts a new cycle while the current certification stays valid; when the new
  cycle is signed off, the previous one is marked Superseded.
- **Dashboards.** Each user has a compliance dashboard showing their current standing and history. Users see their own
  read-only under **My assessments**; assessors get a **People I assess** worklist ordered by who needs attention first.
- **Two ways to give assessors access**: a role-based route (the Compliance assessor role) and an optional profile-based
  route, where a profile field names each user's assessor.
- **Handover.** A part-complete assessment can be taken over by another assessor, and every transfer is logged.
- **Notifications** through Moodle messaging on sign-off, retake, reassignment, approaching expiry and expiry, each
  worded for the person receiving it.
- **Full audit trail**: every status change and ownership transfer is kept, and the plugin fires standard Moodle events
  that appear in the logs.
- **Privacy API** support for export and deletion of personal data.

## Requirements

- Moodle 5.2 or 5.3 (`$plugin->requires = 2026041000`). No other Moodle versions are supported at present; later
  releases will be added as they are tested.
- Any database your Moodle release supports. The plugin uses only XMLDB and the DML API and is tested on MySQL and PostgreSQL.
- No other plugins, no external services and no Composer or build step on the server: the release ZIP works as
  downloaded.
- Moodle cron must be running for expiry reminders and expiry to happen.

## Installation

### Installing via uploaded ZIP file

1. Log in to your Moodle site as an administrator and go to *Site administration > Plugins > Install plugins*.
2. Upload the ZIP file with the plugin code. If the plugin type is not detected automatically, choose *Local plugin
   (local)* under *Show more...*, and set the root directory name to `compliance`.
3. Check the plugin validation report and finish the installation.

### Installing manually

Moodle 5.2 and 5.3 serve their web pages from the `public/` directory, so the plugin goes in:

    {your/moodle/dirroot}/public/local/compliance

Then log in as an administrator and go to *Site administration > Notifications* to complete the installation, or run

    $ php admin/cli/upgrade.php

from the Moodle root.

### What installation creates

- Nine database tables, all prefixed `local_compliance_`.
- A **Compliance assessor** role (shortname `complianceassessor`), assignable at system level, which grants access to
  every user's compliance dashboard. The role is left in place if the plugin is uninstalled, so existing role
  assignments are not silently lost; a reinstall reuses it.
- A daily scheduled task, *Send compliance expiry reminders and mark expired certifications*
  (`\local_compliance\task\check_expiry`), which runs at 02:15 by default.

## Configuration

### 1. Decide who can assess whom

Who can open a user's compliance dashboard (and so assess them) is decided by two independent gates. A person gets in if
either one allows it.

- **Role-based access (always on).** Anyone holding `local/compliance:accessalldashboards` can reach any user's
  dashboard. Assign the **Compliance assessor** role at system level (*Site administration > Users > Permissions >
  Assign system roles*) to the people who should assess others. Managers hold this capability by default.
- **Profile-based access (optional).** Go to *Site administration > Plugins > Local plugins > Compliance*, tick
  **Enable profile-based access** and choose the **Assessor profile field**: a custom text profile field, or one of the
  standard fields ID number, Department, Institution, Phone, Mobile phone, Address or City. Put the assessor's
  **username** in that field for each user, and the named assessor can reach that user's dashboard without the role.

> **Important:** the assessor profile field must be locked so users cannot edit it themselves, otherwise a user could
> name their own assessor. The settings page shows a warning if the chosen custom field is user-editable. For a custom
> field, set *Is this field editable by the user?* to *Not editable* or *Not visible*.

Nobody can ever assess themselves, whatever their roles.

### 2. Review the other settings

On the same settings page:

| Setting | Default | Purpose |
| --- | --- | --- |
| Send the expiry reminder to | Assessor and user | Assessor, or assessor and user. Only the assessor can start a retake; add the user so an expiry never takes them by surprise. |
| Send the expiry notice to | User | User, or user and assessor. Add the assessor if your templates have no reminder days set, since they then get no earlier warning. |
| Accepted evidence file types | Documents, spreadsheets, images | Leave empty to allow any type. |
| Maximum evidence files per assessment | 20 | 0 turns evidence uploads off. |
| Maximum evidence file size | Site upload limit | Per file. |

Evidence limits apply when files are uploaded, so tightening them never affects files already stored.

### 3. Build a template

Go to *Site administration > Plugins > Local plugins > Manage compliance templates* and click **New template**. Choose
whether certifications expire after a period or are permanent, then fill in the version settings (validity period,
optional reminder, overview text, overall comments and evidence) and add your questions. Click **Publish** when it is
ready; only published templates can be assigned.

To change a template later, use **Create draft**, edit the draft and publish it. Typos in the current version can be
fixed in place with **Correct wording** without creating a new version.

### 4. Assess a user

Assessors find the plugin on their own profile page, under the **Compliance** section:

- **People I assess** lists the users the assessor already covers. Holders of `accessalldashboards` also get a
  **Find a user** search here to reach someone new.
- On a user's dashboard, **Assign template** creates the assessment and opens the completion screen.
- Items save as they are answered. When every required item is complete, **Sign off** certifies the user.
- **Retake** on the dashboard starts a renewal; **Reset** clears a part-complete assessment.

Users see their own certifications read-only under **My assessments** on their profile.

## Tips

### Give template management to someone who isn't a manager

Managers can build templates by default. To let someone else do it, such as a health and safety lead, without giving
them the whole Manager role:

1. Go to *Site administration > Users > Permissions > Define roles* and click **Add a new role**.
2. Leave the archetype as *No role*, give the role a name such as *Compliance template manager*, and tick *System* under
   *Context types where this role may be assigned*.
3. Allow `local/compliance:managetemplates` and `moodle/site:configview`. The second capability makes *Site
   administration* appear in their navigation, so they can reach **Manage compliance templates**. They only see the
   pages their capabilities allow.
4. Assign the role at system level under *Site administration > Users > Permissions > Assign system roles*.

The *Site administration* link appears after the user's next login. Template text can contain HTML, so give this role
to trusted staff only.

### Track equipment as well as people

Compliance isn't only about people. Fire extinguishers, ladders, harnesses, vehicles and portable appliances all need
regular, recorded inspections. For example, a site could build a *Ladder inspection* template that is valid for six
months, with checks on the stiles, rungs, feet and labels and a photo as evidence. Each ladder is then signed off and
flagged for re-inspection before its certificate runs out.

To do this, create each item of equipment as a Moodle user:

- **Use the *No login* authentication method.** The account can't be used to log in, and Moodle never sends email to it.
  Don't suspend the account instead: suspended users don't appear in **Find a user**.
- **Give it a recognisable name and username**, such as *Ladder L-014* and `equip-ladder-l014`. Moodle requires an
  email address, so use a placeholder address that nobody reads.
- **Send the expiry notice to the assessor as well.** By default it goes only to the user, which here is an account
  nobody reads. Set *Send the expiry notice to* to *User and assessor* so a person hears when an inspection has lapsed.
  The expiry reminder always goes to the assessor. This setting applies to all certifications, not just equipment, so
  assessors will also hear when the people they assess lapse.
- **Keep equipment accounts out of everything else.** They count as users, so check that cohort sync, site-wide
  enrolment rules and anything else that acts on "all users" leave them alone. If your hosting plan charges per user,
  check whether accounts that can't log in still count towards that total. Putting a value such as *Equipment* in a
  profile field like *Department* makes these accounts easy to filter.
- **Profile-based access works for equipment too.** Put the responsible person's username in the equipment's assessor
  profile field, and the item appears in their **People I assess** list.

## Capabilities

All capabilities are at system level.

| Capability | Allows | Default |
| --- | --- | --- |
| `local/compliance:managetemplates` | Create, edit, publish, archive and delete templates | Manager |
| `local/compliance:assess` | Act as an assessor on any dashboard the user can reach | Authenticated user |
| `local/compliance:accessalldashboards` | Reach any user's compliance dashboard | Manager, Compliance assessor |
| `local/compliance:viewown` | View one's own certifications, read-only | Authenticated user |
| `local/compliance:deleteassessments` | Permanently delete a user's assessment with all its records and evidence | Manager |
| `local/compliance:viewreports` | View the site-wide compliance report (reserved for a future release) | Manager |

`assess` is granted to every authenticated user because it is dashboard access, not this capability, that controls
who can assess whom.

## Notifications

The plugin adds five message providers. Users can change how they receive each one under their notification
preferences; all default to web and email.

| Notification | Sent to |
| --- | --- |
| Your assessment signed off | The user |
| New assessment cycle started for you | The user |
| Assessment ownership changed | Whichever of the previous and new assessor did not make the change |
| Certification expiry reminder | The assessor, and the user if *Send the expiry reminder to* is set to *Assessor and user* |
| Certification expired | The user, and the assessor if *Send the expiry notice to* is set to *User and assessor* |

Reminders are set per template version as a number of days before expiry, and are sent once per certification.

## Privacy

The plugin stores personal data: which compliance requirements apply to each user, the answers, notes, comments and
evidence recorded about them, who recorded each item and when, and the history of status changes and handovers. Message
content is stored by Moodle's messaging system, and evidence files by Moodle's file system.

The plugin implements the Moodle Privacy API, so this data is included in data exports and handled by data deletion
requests:

- Deleting a user's data as the **subject** of assessments removes their assessments entirely, including evidence.
- Deleting a user's data as an **assessor** anonymises them (shown as *Deleted user*) rather than deleting what they
  recorded, because those records are other people's certifications.
- Template definitions are site content and are kept; only the record of who last edited them is cleared.

Deleting a user account through the normal admin route does not remove their compliance history; use a data deletion
request through *Site administration > Users > Privacy and policies* for that. Uploaded evidence is kept for as long as
its assessment exists: there is no automatic retention period yet.

## Known limitations

- Assessments are assigned one user at a time; there is no bulk or cohort assignment yet.
- Role-based access is site-wide; it cannot yet be limited to a cohort.
- Only the assessor completes an assessment; users cannot sign individual items themselves.
- Expiry is informational: an expired certification does not restrict access to courses or the site.

## Support

- Bug reports and feature requests: <https://github.com/anoraklabs/moodle-local_compliance-issues/issues>

When reporting a bug, please include your Moodle version (*Site administration > Notifications* shows it), the
plugin version, your database type and the steps to reproduce it.

## License

2026 Anorak Labs

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public
License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY; without even the implied
warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see
<https://www.gnu.org/licenses/>.
