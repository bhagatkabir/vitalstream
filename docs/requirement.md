# Healthcare IoT Monitoring Platform — Requirements

Based on [design.md](./design.md).

## 1. Data generator

- Create tenants, facilities, wards, patients, devices and API keys.
- Give each patient a random `patient_ref`.
- Save names, MRN and beds in the identity vault. Save everything else in platform metadata.
- Link devices to patients, including changes over time.
- Use a fixed seed so the same data can be made again.
- Mark all data as synthetic.
- Check afterwards that every patient exists in both places.

## 2. Device simulator

- Send readings over HTTPS with an API key.
- Give each reading a unique `event_id`, and reuse it when retrying.
- Make readings realistic (normal levels, daily pattern, noise).
- Make the reading interval a setting (default 5 seconds).
- Add problems on purpose: spikes, worsening, silent devices, retries, bad data.
- Record those problems so we can check that alerts fire.

## 3. Ingestion API

- Check the API key and find the device's tenant.
- Validate the reading.
- Send it to Kafka (`readings.raw`).
- Reply `202` only after Kafka has saved it.
- Limit request rates.

## 4. Stream processor

- Clean up units and formats.
- Find the patient wearing the device at the reading time.
- Save to TimescaleDB, skipping duplicates.
- Update the latest value in Redis.
- Send to `readings.clean`.
- Send failed readings to `readings.dlq` with the reason.

## 5. Alert engine

- Check limits (for example, SpO₂ below 90%).
- Check conditions that last (for example, heart rate above 120 for 5 minutes).
- Alert when a device stops sending.
- Don't repeat the same alert.
- Alert only for admitted patients.
- Put only the `patient_ref` in alerts, never names or beds.
- Escalate alerts nobody acknowledges.

## 6. Notification service

- Use fixed message templates.
- Get the ward and bed from the Identity service, never the name.
- Send to on-duty staff by SMS, email or push.
- If the Identity service is slow, send anyway with the device location.
- Don't keep or log the ward and bed.

## 7. Identity service

- The only service that can read the identity vault.
- Give each caller only the fields it is allowed to see.
- Log every lookup.

## 8. Read API and clinician app

- Staff log in with Cognito.
- Show only the user's own tenant's data.
- Show reading history, live values, alerts and summaries.
- Show patient names only after login.
- Let staff acknowledge alerts.

## 9. AI summaries

- Write shift handovers, trend summaries and daily reports.
- Send the LLM placeholders instead of names.
- Check the output. If it fails, use a plain summary.
- Store summaries with placeholders, not real names.
- Never use AI for alerts.

## 10. Archive and reports

- Copy raw readings to S3.
- Copy cleaned readings to S3 as Parquet for Athena reports.
- Allow replaying old data.

## 11. General requirements

- **Scale:** 100,000 devices, 20,000 readings per second.
- **No data loss:** Kafka keeps 3 copies. Retried readings are stored once.
- **Tenant separation:** each tenant sees only its own data.
- **Privacy:** no names in Kafka, logs or the LLM. No phone numbers, addresses or national IDs anywhere.
- **Security:** encrypt everything. Store API keys as hashes. Keep secrets in AWS Secrets Manager.
- **Availability:** run across multiple AWS availability zones.
- **Monitoring:** logs, metrics and alarms in CloudWatch.
- **Deployment:** Terraform and GitHub Actions.

## 12. Open questions

- Where are alert rules, staff and duty rosters stored?
- Where are alerts, acknowledgements and summaries stored?
- Which vital signs does a reading contain, and in what units?
- How long do we keep data in TimescaleDB?
- Which LLM do we use?
- Is a clinician app UI in scope, or only the Read API?
- How do we run everything locally for development?

## 13. Done when

- The same seed always creates the same data.
- The platform handles 20,000 readings per second without losing any.
- A retried reading is stored only once.
- Every problem the simulator adds raises an alert.
- Alert messages never contain patient names.
- One tenant can never see another tenant's data.
- Every identity lookup is logged.
