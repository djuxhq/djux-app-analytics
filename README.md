# Djux App: Analytics

Event tracking and basic metric payloads.

## Install

Add `analytics` to `INSTALLED_APPS`, include `analytics.urls`,
and run migrations.

```python
INSTALLED_APPS += ["analytics"]
urlpatterns += [path("api/analytics/", include("analytics.urls"))]
```

## API

- `GET /api/analytics/analytics/` - list records
- `POST /api/analytics/analytics/` - create a record
- `GET /api/analytics/analytics/<slug>/` - retrieve a record
- `PUT/PATCH /api/analytics/analytics/<slug>/` - update a record
- `DELETE /api/analytics/analytics/<slug>/` - delete a record

The primary model is `AnalyticsEvent`. Records include `name`, `slug`,
`description`, `status`, and flexible JSON `metadata` fields.
