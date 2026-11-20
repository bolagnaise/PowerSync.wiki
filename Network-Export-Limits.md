# Network export limits / Flexible Exports

Use **Configure > Advanced settings > Network export limits / Flexible Exports** to read an export envelope from the site's approved controller. Choose **Monitoring** to show the envelope and suppress intentional PowerSync export. Choose **Off** to ignore the envelope. PowerSync supports monitoring and the site’s certified equipment remains responsible for active enforcement.

Select **Certified export-limit entity** and any available status, expiry and schedule entities. Select a connection-point grid power sensor for the whole site. Use positive for import and negative for export.

After saving, check the current envelope, status, expiry and measured connection-point power. If the envelope is stale, verify the permitted limit with the approved controller. The optimizer's [Maximum grid export](Optimization-Settings#grid--site-constraints) is a separate planning input.

## Field reference

### Network export limits / Flexible Exports — existing installation

| Field | Meaning / input | Fallback / limits |
| --- | --- | --- |
| Operating mode | Off ignores the source. Monitoring displays the envelope and suppresses intentional PowerSync export. | Saved/detected value or the form’s shown fallback |
| Certified export-limit entity | Select the original read-only W or kW entity exposed by certified inverter, gateway, or vendor equipment. | Saved/detected value or the form’s shown fallback |
| Envelope status entity | Optional source status entity. Invalid, unavailable, expired, error, or offline states make the live envelope invalid. | Saved/detected value or the form’s shown fallback |
| Envelope expiry entity | Optional timestamp entity for the live envelope's expiry. | Saved/detected value or the form’s shown fallback |
| Envelope schedule entity | Optional entity with a schedule attribute containing start, end, and limit_w entries. | Saved/detected value or the form’s shown fallback |
| Connection-point grid power entity | Current aggregate grid/PCC power in W or kW, using positive import and negative export. | Saved/detected value or the form’s shown fallback |
| Envelope scope | Choose the scope reported by the approved equipment. | Saved/detected value or the form’s shown fallback |
| Site-approved fallback limit | Fixed export limit in watts from the connection agreement, used when the live envelope is stale or invalid. Zero is valid. | 0–100000 W; step 50 |
| Additional safety margin | Extra headroom below the effective limit in watts. The calculated margin is at least 250 W or 5%, whichever is larger. | 250–10000 W; step 50 |
| Site phase count | Number of phases at the connection point. | 1–3; step 1 |
| All exporting DER is covered by the approved limiter | Confirm only when every battery and inverter capable of export is included in the approved whole-site control path. | Saved/detected value or the form’s shown fallback |
