# Firestore Document Writer

A server-side Google Tag Manager tag from Duga Digital.

## How it works

The tag stores a visitor's web session in Firestore, so it can be matched to an offline conversion later. Each document holds the landing page, referrer, user agent, consent strings, client ID, session ID, UTM parameters and click identifiers, and an expiry date set by **TTL**.

- **Consent**: nothing is written when the event has no consent string, or when both ad storage and analytics storage are denied. Without ad storage consent, click identifiers, the IP address and user data are left out.
- **User data**: when ad storage is granted, email and phone are normalised and stored as SHA-256 hashes.
- **Document ID**: the client ID by default, or the value you enter. When an email is present it is used automatically.

Read the documents back with the [Firestore Campaign Reader](https://github.com/duga-digital-public/gtm-template-firestore-reader) or the [Firestore Client ID ad reader](https://github.com/duga-digital-public/gtm-template-firestore-client-id-reader). To have Firestore delete expired documents, add a TTL policy on the `timestamp_delete` field.

## Conversion event rules

Each document keeps a `conversion_event` field. By default the current event replaces the stored one. Add rows to **Conversion event rules** to change that for specific events:

- **Never overwrite**: once this event is stored, later events don't replace it. For example, keep `book_appointment` once a visitor has booked.
- **Only if empty**: this event is stored only when no conversion event is recorded yet. For example, `login`.
- **Never store**: this event never becomes the conversion event. For example, `consent_update`.

## Setup

1. Turn on Firestore (Native mode) in your Google Cloud project.
2. Give the server container's service account the **Cloud Datastore User** role on that project, so the template can write to Firestore. On Cloud Run this is the Cloud Run service's own service account. On other hosts (for example Stape or Addingwell) it is the service account whose key is set through `GOOGLE_APPLICATION_CREDENTIALS`.
3. In the template, enter your project ID in **Google Cloud Project ID** and your collection in **Firestore Collection Path**.

If the service account has no access, the template doesn't show an error in the GTM interface. The request fails and the failure is only logged in the server container's console.

## Licence

Apache 2.0. See [LICENSE](LICENSE).
