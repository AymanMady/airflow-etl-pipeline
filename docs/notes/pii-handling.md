# Handling personal data

## Minimise

Only ingest the personal fields a use case needs. Data not collected cannot leak.

## Pseudonymise early

Replace direct identifiers (email, phone) with a keyed hash in the silver
layer:

```sql
encode(hmac(email, :secret_key, 'sha256'), 'hex') as customer_hash
```

A keyed hash (HMAC) resists dictionary attacks; a plain hash does not.

## Restrict access

Keep raw personal data in a separate schema with restricted grants, and expose
only pseudonymised or aggregated tables to analysts.

## Retention and deletion

Define how long personal data is kept and make sure a deletion request can be
applied to every layer, including backups.
