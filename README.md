# QR Dine — Flutter Customer Mobile App

Native Cupertino Flutter customer app with **Supabase Auth** (login, signup, magic link & confirmation resend) for scanning table QR codes, browsing restaurant menus, placing orders, and live order tracking.

> Standalone export of `mobile/qrdine_customer` from the [qrdine_bd](https://github.com/MugdhoandMuntaha/qrdine_bd) monorepo.

## Getting Started

```bash
flutter pub get
flutter run --dart-define=API_BASE_URL=http://<YOUR_LAN_IP>:3000
```

For production, pass your deployed `qrdine-api` HTTPS URL as `API_BASE_URL`.
