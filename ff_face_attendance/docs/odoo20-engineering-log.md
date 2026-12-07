# Odoo 20 Engineering Log

## 2026-12-07 — Port `ff_face_attendance` from 19.0 to 20.0

- Evidence inspected: local Odoo 20 source/runtime, manifest, HR attendance
  assets, controllers, models, security, views, wizards, translations and the
  existing focused tests.
- Decisions: bumped the manifest to `20.0.0.0.0`; migrated ACLs to
  `ir.access` CSV format and company restrictions to Odoo 20 `ir.access`
  records; replaced all `ir.config_parameter.get_param/set_param` calls with
  typed `get_str/set_str` APIs; updated the current kiosk-flow tests to use the
  dedicated enrollment route and its short-lived HR session.
- Verification: disposable database `ff_face_attendance_o20_20261207`; command
  used `odoo-bin --test-enable --test-tags=/ff_face_attendance -i
  ff_face_attendance --stop-after-init`; result `15 tests, 0 failed, 0 error(s)`.
- Boundaries: no external face-service installer, pairing, camera hardware,
  production database, biometric accuracy, or Apps review was tested; the local
  Odoo service was not restarted.
