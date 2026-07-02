# CareCircle v3.4.1 - Quality of Life Update

This version builds on v3.3 Medication Center. It does not add a new Firestore collection. It improves the dashboard and makes existing information easier to act on.

## New in v3.4

- Needs Attention dashboard card
- Overdue task alerts
- Medication refill alerts
- Tomorrow / Next Up dashboard card
- Navigation badges for appointments, tasks, medications, and dashboard alerts
- Improved global search placeholder
- Version footer
- Better alert styling

## Deployment

Upload the ZIP contents to your repo root and deploy with GitHub Pages.

## Firebase Rules

No rule changes are required if you already deployed v3.3 rules. The included `firestore.rules` file is unchanged from v3.3 and is included for convenience.

## Testing checklist

1. Sign in as admin.
2. Confirm dashboard loads.
3. Add a task with yesterday's due date. It should show under Needs Attention.
4. Add a medication with a refill date within 7 days. It should show under Needs Attention and Refill Watch.
5. Sign in as a family member and confirm badges/alerts still display, but delete controls remain restricted.


## v3.4.1 Appointment updates

- Driver / Transportation is now a dropdown: Brent, Dean, Para Transit, or Other.
- Other shows a custom name field.
- Appointments now include three timing sections:
  - Appointment time
  - Pickup window from Maple Ridge
  - Pickup window from the appointment location
