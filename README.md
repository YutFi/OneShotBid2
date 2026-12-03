
<div align="center">

<img src="screenshots/banner.png" alt="OneShotBid: One shot to win. The live auctions list and an auction with bids placed, from the browser demo." width="100%" />

<br />

# OneShotBid

**One shot to win.**
An online auction platform: sellers list items with a start price and a time window, buyers place bids, the highest bidder wins when the clock runs out, gets a notification and pays.

<br />

[![Try the demo](https://img.shields.io/badge/Try_the_browser_demo-ffd700?style=for-the-badge&logoColor=1a1a40&logo=googlechrome)](https://yutfi.github.io/OneShotBid2/)
[![Platform](https://img.shields.io/badge/Jakarta_EE_10-GlassFish_7-ff6a00?style=for-the-badge)](#run-the-full-app)
[![Android](https://img.shields.io/badge/Android_APK-None-6b7280?style=for-the-badge&logo=android&logoColor=white)](#two-versions)

![Java](https://img.shields.io/badge/Java_17-ed8b00?style=flat-square&logo=openjdk&logoColor=white)
![JSP](https://img.shields.io/badge/JSP_and_Servlets-063970?style=flat-square)
![GlassFish](https://img.shields.io/badge/GlassFish_7-f68b1f?style=flat-square)
![Apache Derby](https://img.shields.io/badge/Apache_Derby-d22128?style=flat-square&logo=apache&logoColor=white)
![Ant](https://img.shields.io/badge/Apache_Ant-a81c7e?style=flat-square&logo=apache&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_demo-f7df1e?style=flat-square&logo=javascript&logoColor=black)

[Two versions](#two-versions) · [Features](#features) · [How it works](#how-it-works) · [Run the full app](#run-the-full-app) · [Structure](#project-structure) · [Known limits](#known-limits)

<sub>The banner shows the browser demo (sample auctions, data kept in your browser). It is not the GlassFish app.</sub>

</div>

<br />

## Two versions

| | Browser demo (`docs/`) | Full app (`src/`, `web/`) |
| --- | --- | --- |
| Runs on | Any browser, GitHub Pages | GlassFish + Derby (your machine or server) |
| Data | Stored in *your* browser only | Shared Derby database |
| Users | Switch the "Bidding as" name | Real sign-up and login |
| Purpose | Try the flow instantly | The real project |

The demo follows the same rules as the real app: a bid must beat the start price and the current highest bid, auctions end at their end time, the winner is notified and can pay (no real payment happens in the demo).

**Try it in your browser:** <https://yutfi.github.io/OneShotBid2/>. It works once GitHub Pages is switched on (Settings → Pages → Source: **GitHub Actions**).

**Android:** there is no APK. This is a server-side web app, so open the site on a phone browser instead.

![Demo on a phone](screenshots/demo-mobile.png)

## Features

| | |
| --- | --- |
| 🔐 **Accounts** | Sign-up, login and logout, plus an admin flag for managing auctions. |
| 📝 **Auctions** | Create, edit and delete auctions with image upload. |
| 💸 **Bidding** | Place bids with validation and see a live bid history. |
| ⏱️ **Auction end** | Auctions end automatically. The winner gets a notification and a payment page. |
| 🔔 **Notifications** | A notifications page for won items and updates. |
| ✨ **Animated, responsive pages** | A shared `web/css/modern.css` with fade-ins, staggered cards and hover effects. It respects *reduce motion*. |

## How it works

```mermaid
flowchart LR
  A["Browser<br/>JSP pages + modern.css"] --> B["Servlets<br/>Login, Signup, PlaceBid,<br/>AddAuction, MakePayment ..."]
  B --> C["Beans<br/>Auction, Product, User"]
  B --> D[("Apache Derby<br/>auction_db")]
  B --> E["Image folder<br/>~/auction-images"]
  F["AuctionEndChecker"] --> D
```

1. JSP pages in `web/` render the screens and call servlets in `src/java/servlets/`.
2. Servlets validate input (for example a bid must beat the start price and the highest bid), then read and write the Derby database through `DBConnector`.
3. `AuctionEndChecker` closes auctions at their end time, so the winner can be notified and pay.
4. Uploaded images are saved to a folder on the server and served by `ImageServlet`.

## Run the full app

Requirements: JDK 17+, GlassFish 7 (Jakarta EE 10) and Apache Derby (bundled with GlassFish), or NetBeans with GlassFish.

1. **Start Derby** (network server on port 1527) and create the database:
   ```text
   ij> connect 'jdbc:derby://localhost:1527/auction_db;create=true;user=app;password=app';
   ij> run 'database/schema.sql';
   ```
2. **Image folder.** Uploaded images are saved to `~/auction-images` (or `C:\auction-images` on Windows). Change it with `ONESHOTBID_IMAGE_DIR`.
3. **Build.** Open the project in NetBeans (Ant) and *Run*, or take `OneShotBid.war` from the latest *Compile and package WAR* workflow run and deploy it: `asadmin deploy OneShotBid.war`.
4. Open `http://localhost:8080/OneShotBid/` and sign up.

Optional settings (environment variables): `ONESHOTBID_DB_URL`, `ONESHOTBID_DB_USER`, `ONESHOTBID_DB_PASS`, `ONESHOTBID_IMAGE_DIR`.

## Project structure

```text
src/java/servlets/   Login, Signup, PlaceBid, AddAuction, EditAuction, MakePayment, ImageServlet ...
src/java/bean/       Auction, Product, User
src/java/util/       DBConnector (reads settings from environment variables)
web/                 JSP pages + css/modern.css
database/schema.sql  Derby tables (reconstructed from the code's SQL)
docs/                Static browser demo (GitHub Pages)
screenshots/         README images
.github/workflows/   build.yml (compile + WAR), pages.yml (deploy the demo)
```

## Known limits

- The browser demo was tested in headless Chrome (bidding rules, auction end → win → pay, creating auctions, persistence, mobile layout, no console errors).
- CI compiles the Java sources and packages the WAR. The full application has **not** been started against a live GlassFish/Derby instance, and `schema.sql` is reconstructed from the code, so compare it with your real database first.
- **Passwords are stored and compared as plain text.** Before any real use, hash them (for example PBKDF2 or bcrypt) in `SignupServlet` and `LoginServlet`.
- The database account `app/app` is a development default. Change it for anything public.

<div align="center">

<br />

<sub>Built by Ariff Lutfi Bin Shahrim (UiTM).</sub>

<br />

**OneShotBid** · One shot to win.

</div>
