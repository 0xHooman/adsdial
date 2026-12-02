# AdsDial: Ad-Production ERP & Creator Platform

> The operating system of an ad-making agency (jingles, voice-overs, motion graphics, AI videos): from order to delivery, payments and payouts, all in one platform.
> [adsdial.com](https://adsdial.com)

This is a **case study**; the product source is proprietary.

## The problem

An ad agency juggles hundreds of small orders. Each passes through scripting, voice-over, editing, review and client approval, and involves staff, freelancers and payments at every step. Spreadsheets and chat groups don't scale: work gets lost, deliveries slip, and paying people correctly becomes a monthly fire drill.

## What AdsDial does

- **Order-to-delivery workflow:** every project moves through defined stages, with assignments, deadlines and client approval.
- **Money end to end:** client payments with splits, payouts to freelancers, GST invoicing and statutory payroll.
- **Secure delivery:** unpaid final videos are watermarked automatically.
- **An LLM project copilot** that helps the team reassign tasks and create payment links.
- **Web and mobile apps** for staff and creators, with real-time chat.

## My role

I owned the Go/PostgreSQL backend, the Next.js web app and the React Native mobile app.

## Engineering highlights

- **Go backend** (chi, pgx) on PostgreSQL with **160+ migrations** and **about 15 role-based access levels**.
- **Custom over-the-air updates** for the Expo mobile app, using content-addressed bundles served by Caddy.
- **ffmpeg pipeline** for watermarking and media processing.
- **Payments:** Razorpay payment splits, Route payouts to creators, GST invoicing.
- **WebSocket chat**, statutory payroll, and an **idempotent ERP-to-CRM sync** with [ConnectDial](https://github.com/0xHooman/connectdial).
- **Production hardening** and zero-downtime deployments for an eight-person team.

## Architecture

```mermaid
flowchart LR
  Web[Next.js web] <--> API[Go API<br/>chi · pgx]
  Mobile[React Native app<br/>custom OTA] <--> API
  API <--> DB[(PostgreSQL)]
  API --> Media[ffmpeg<br/>watermarking]
  API --> Pay[Razorpay<br/>splits · Route payouts]
  API --> Copilot[LLM project copilot]
  API <-->|idempotent sync| CRM[ConnectDial CRM]
```

## Stack

Go · chi · pgx · PostgreSQL · Next.js 15 · React Native · Expo · Tailwind · WebSockets · Caddy · Docker · ffmpeg · Razorpay

---

Built by [Suryanshu Yadav](https://github.com/0xHooman)
