# CredNexus AI – My Contribution

This README describes my part of the CredNexus AI team project: designing the operations screens with Google Stitch, building them in Emergent, and connecting them to Notion as the data source.

The wider project is an early-intervention system for retail loans. The officer reviews each case, the approver makes the decision, and the system never contacts a customer. All data is synthetic.

## Summary

- **Screen design with Google Stitch.** I set up the shared design system and generated the four main screens: Run Dashboard, Officer Worklist, Officer Case Detail, and Approver Queue.
- **Application build with Emergent.** I turned the Stitch designs into a working responsive web app with routes, forms, tables, validation, and role-based views.
- **Notion integration.** I connected the Daily Worklist, Officer Case Detail, and supporting screens to the Notion databases, so Notion holds the source data and the app displays it.

## 1. Screen design in Google Stitch

I created a Stitch project named "CredNexus AI – Operations Console" and set its design direction:

- A desktop-first banking operations console that scales down to tablet.
- A persistent left sidebar with Runs, Daily Worklist, and Approvals.
- A header showing the page title, a Demo environment label, and the signed-in user and role.
- Restrained colours, with every status also shown as a text label:
  - Urgent: red
  - Review: amber
  - Watch: blue or neutral
  - Success: green
  - Error: red
- Accessible forms, with visible labels and clear validation messages.

I then generated each screen in order and reviewed its layout and states:

| Screen | Route | Key elements |
|---|---|---|
| Run Dashboard | `/runs` | Run date picker, Start Run button, run status, and result totals (loans checked, event flags, Urgent, Review, Watch, and problems) |
| Officer Worklist | `/worklist` | Only the officer's assigned cases, Urgent before Review, filters, and search |
| Officer Case Detail | `/cases/{case_id}` | One continuous page with Customer Details and sections A to D (Why Flagged, Verify Cause, Suggested Actions, and Case History) |
| Approver Queue | `/approvals` | Submitted cases, oldest first, with Approve, Reject, and Send back options |

I used the Stitch output as a visual reference only. The working logic was built in Emergent.

## 2. Building the screens in Emergent

I used the Stitch designs as the reference when building the app in Emergent:

- **Application shell:** sidebar, header, user and role indicator, and notification area.
- **Run Dashboard:** date validation, the Start Run action, and status and result display.
- **Officer Worklist:** server-side filtering so officers see only their own cases, with the required default sort order.
- **Officer Case Detail:** system-generated values are shown read-only and visually separated from officer inputs. Officers can edit confirmed cause, notes, proposed priority (with a required reason), and drafts.
- **Approver Queue:** the three decision options, with comments required for Reject and Send back.
- **States:** loading, empty, error, and not-found states on every screen.
I checked the build against the screen specification, so every field, label, and control matches the design.

Web URL - https://lease-risk-hub.emergent.host/?utm_source=share


## Landing page -

![CredNexus AI landing page](landing_page.png)


## Demo video -

https://github.com/user-attachments/assets/c4b19bd0-5b9d-48c5-b936-8fbdab87110b


## 3. Integration with Notion

I connected the app to Notion so that Notion is the source of truth for case data.

1. **Connection and access.** I used the existing Notion integration, "Cred Nexus Team Testing", and shared each required database with it: Cases, Runs, Bank Events, Policy Rules, and Audit Log. I checked each database separately, since sharing one does not share the others.
2. **Configuration.** I mapped each database to its own environment variable (for example, `NOTION_CASES_DATABASE_ID`) and stored the integration secret as `NOTION_API_KEY` in Emergent's server-side secrets. I used only the database ID, not the full URL.
3. **Daily Worklist.** I connected the worklist to the Cases database, mapped the Notion properties to the UI fields, applied the officer assignment filter, and removed the sample rows. The screen shows loading, empty, and error states.
4. **Officer Case Detail.** I made the detail page fetch the record by its unique Case ID, not by customer name, so the row selected in the worklist opens the matching record. If no record matches, it shows a not-found state.
5. **Run Dashboard and supporting data.** I connected run history to the Runs database and the events, policy rules, and audit history to their databases, using the properties that exist in Notion.
6. **Pagination, search, and sorting.** I used Notion's cursor-based pagination so the app does not treat the first page as the full database. I added search by Case ID or customer name and sorting by risk score and due date.
7. **End-to-end test.** I checked the integration with a synthetic case, confirming that the worklist and detail page show the same Case ID and matching values, and that no sample customer names appear.

## Security

- The Notion API key stays on the server. It does not appear in frontend code, browser storage, logs, screenshots, or chat prompts.
- Database IDs are kept in environment settings, not in the code.
- The integration has access only to the databases it needs.
- Role permissions are enforced on the backend, not only by hiding buttons.

## Troubleshooting I handled

| Problem | Fix |
|---|---|
| 401 unauthorized | Check that `NOTION_API_KEY` is the current secret, with no extra spaces. |
| 403 or object not found | Share that exact database with the integration and check the ID. |
| No cases appear | Check that the Cases variable holds the database ID, not the URL, and that the database is shared. |
| Worklist has cases but the detail page is blank | Check the row navigation and make sure the detail query uses the same Case ID. |
| Some properties are empty | Check the exact property name and type in Notion, then the backend mapping for that type. |
| Only part of the data appears | Check pagination and cursor handling. |
| A variable is undefined | Compare the variable name in Emergent with the name in the code, then redeploy. |

## Tools

Google Stitch (screen design) · Emergent (app build) · Notion (data source and integration)
