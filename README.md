# MTGManager

**MTGManager** is a cross-platform app for **Android** and **Windows PC** designed to manage your *Magic: The Gathering* collection, binders, decks (with advanced analysis dedicated to **Commander / EDH**), multi-store prices and automatic sync between devices with an **Offline-First** architecture.

---

## Download the Latest Version

Download the latest published release directly from the [Latest Release (`latest-android`)](https://github.com/daniele96v/MTGManager-releases/releases/tag/latest-android) page:

| Platform | File | Direct Link |
| :--- | :--- | :--- |
| **Android** (Smartphone & Tablet) | `MTGManager-release.apk` | [Download Android APK](https://github.com/daniele96v/MTGManager-releases/releases/download/latest-android/MTGManager-release.apk) |
| **Windows PC** (x64) | `MTGManager-Windows-x64.msi` | [Download Windows Installer (.msi)](https://github.com/daniele96v/MTGManager-releases/releases/download/latest-android/MTGManager-Windows-x64.msi) |

---

## Main Features

### Offline Card Catalog & Advanced Search
- **Offline-First local SQLite database**: browse tens of thousands of cards, Oracle texts, legalities and prices even without an internet connection.
- **Quick and advanced filters**: instant search by name, Oracle text, colors and color identity (with interactive vector MTG symbols), type, mana value (CMC), rarity, set, legal format and price range.
- **Special cards & reprints**: full support for double-faced cards (DFC / Transform / Modal DFC with 3D flip), Split, Adventure, Meld, Tokens, full-screen HD zoom and edition/artwork switching in an overlay.
- **Browse by set**: tap the set of any card to instantly explore the whole expansion.

### Collection, Binders & Value Tracking
- **Flexible organization**: manage **Binders** (*Main Collection*, *Trades*, custom binders), **Decks in Collection** and **Lists / Wishlists** (excluded from the total value).
- **Per-copy details**: finish (*Normal*, *Foil*, *Etched*), Cardmarket conditions (*MT* → *PO*), language, notes, **Proxy** flag (valued at €0.00 in the portfolio) and quick moves between binders.
- **Value History Chart**: automatically tracks your portfolio value over time (total or per binder/deck) with minimum, maximum and change.
- **Customizable sorting and grouping**: 9 sorting criteria (Date added, Name, Price, CMC, WUBRG Color, Type, Rarity, Set & Number, Quantity), ascending/descending direction and multiple grouping.

### Deck Builder & Complete Commander / EDH Suite
- **Modern Decks view**: 2-column full-art grid on Android (with Grid/List toggle, deck search bar and quick actions on long-press / `⋮` menu) and Master-Detail layout on PC (with right-click context menu).
- **EDHREC-style quick-jump sidebar**: jump instantly to Creatures, Instants, Sorceries, Lands… inside any deck.
- **Decks in Collection**: assemble a physical deck by automatically moving cards out of your binders, detect differences (*Reconcile*) and disassemble the deck with 1 tap, returning every card to its original binder.
- **Real-time rule validation**: format checks (*Commander*, *Standard*, *Pioneer*, *Modern*, *Legacy*, *Vintage*, *Pauper*, *Brawl*, *Casual*), singleton/4x, color identity and **automatic legality change alerts**.
- **Advanced Report & Rule 0**:
  - **Commander Bracket (1–5)** updated to the WotC definitions with automatic detection of *Game Changers*, *Mass Land Denial*, *Extra Turns* and *Tutors*.
  - **Power Level (1.0 – 10.0)** and **6-Axis Radar Chart** (*Manabase*, *Speed*, *Consistency*, *Interaction*, *Synergy*, *Closing*).
  - **Salt Score, 11 Salt Families & 22 Salt Personalities** with *Loudest Card* and a **Rule 0 sheet** you can copy with 1 click.
  - **Mathematical Manabase Analysis (Hypergeometric)**: `0–100` scores, Land Drop probabilities `T1–T6` and a list of cards at risk of *Color Screw*.
- **Combos & Live Suggestions**:
  - Integrated **Combo** tab powered by **Commander Spellbook** (complete and near-complete combos with step-by-step instructions).
  - **EDHREC** tab with *Top Cards* and *High Synergy* for your Commander (filterable by *Owned cards only* and *Hide cards already in deck*).
- **Statistics & Hand Simulator**: mana curve, color distribution vs sources, functional roles compared with EDHREC averages and an opening hand simulator with Mulligan.

### Android Camera Scanner (Offline OCR)
- Continuous card scanning via camera (CameraX + ML Kit) with offline recognition against the local catalog.
- Persistent session queue with manual review, bulk editing (*Foil/Normal*, *Main/Sideboard*), *Lock Set* for opening boosters, already-owned copies indicator, manual zoom/focus and lens selector.

### Multi-Store Prices, Import/Export & Cloud Sync
- **Supported price lists**: **Cardmarket** (EUR), **TCGplayer** (USD), **Card Kingdom** (USD) and **Cardhoarder** (TIX) with EUR/USD currency conversion.
- **Import & Export**: import from `.txt`/`.csv` files (also via **Drag & Drop** on PC) and from **public Moxfield / Archidekt URLs**; TXT export and full **Local JSON Backup**.
- **PC ↔ Android Cloud Sync**: automatic and secure sync of your account between computer and smartphone.

### Customization & Interface
- **4 theme modes**: *Dark*, *OLED Black*, *Light* and *System*.
- **11 selectable accent colors**: *Native Blue*, *Amber*, *Gold*, *Sage Green*, *Turquoise*, *Indigo*, *Lavender*, *Coral*, *Magenta*, *Red* and *Orange* (synced across devices).

- **Bilingual UI (English & Italian)**: automatically follows your system language on first launch (`English` or `Italiano`), with a live switcher anytime under **Settings → Appearance & Language**.

---

## Installation & Updates

### Android
1. Open the [Download Android APK](https://github.com/daniele96v/MTGManager-releases/releases/download/latest-android/MTGManager-release.apk) link from your phone's browser.
2. Open the downloaded `.apk` file and, if asked, allow installation from unknown sources.
3. **Automatic updates**: on startup the app automatically checks whether a new version is available and offers to download and install it directly from the app.
4. **First launch**: go to **Catalog** (or **Settings**) and download the offline card catalog + prices to enable instant search, the scanner and images.

### Windows PC
1. Download [MTGManager-Windows-x64.msi](https://github.com/daniele96v/MTGManager-releases/releases/download/latest-android/MTGManager-Windows-x64.msi).
2. Run the `.msi` installer (it automatically creates Start Menu and Desktop shortcuts).
3. To update to a new version, simply install the new `.msi` over the previous one (local databases are preserved).

---

## Personal Cloud Sync (PC ↔ Android with free Supabase)

MTGManager works **100% offline** even without any account. If you want to automatically sync your collection, decks and settings between **Windows PC** and **Android**, you can connect **your own free Supabase project** in 3 minutes (all your data stays private and under your control):

1. **Create a free project** on [supabase.com](https://supabase.com/) (*New Project*).
2. **Initialize the tables**: in the Supabase left menu open **SQL Editor → New query**, paste the entire content of the [**`supabase_setup.sql`**](https://github.com/daniele96v/MTGManager-releases/blob/main/supabase_setup.sql) file and click **Run**.
3. *(Recommended for personal use)* In **Authentication → Providers → Email** you can disable *"Confirm email"* if you want to sign in immediately without waiting for the confirmation email.
4. **Copy URL and Public Key**: go to **Project Settings → API** (or *API Keys*) and copy:
   - **Project URL** (e.g. `https://xxxxxxxx.supabase.co`)
   - **Publishable Key** (e.g. `sb_publishable_...`, or the public `anon` key)
5. **Connect your devices**: open **MTGManager → Settings → Account & Cloud Sync** on both **Windows** and **Android**, paste the **Project URL** and **Publishable Key** and click **Save server configuration**.
6. **Create the account and sync**: on one of the two devices select **New account**, enter your email and a password (you can leave *Invite code* empty) and sign up; on the other device choose **Sign in** with the same credentials. If both devices already have local data, the app will ask whether to merge them (**Merge local + cloud**) or keep only the cloud data.

---

## Data Sources & Legal Notes

- Card data, legalities, images and symbology: [Scryfall](https://scryfall.com/)
- Multi-store price lists: [MTGJSON](https://mtgjson.com/) & Scryfall
- Combo & Bracket analysis: [Commander Spellbook](https://commanderspellbook.com/)
- Commander recommendations and benchmarks: [EDHREC](https://edhrec.com/)

*MTGManager is unofficial Fan Content permitted under the Wizards of the Coast Fan Content Policy. Magic: The Gathering and its related trademarks, images and symbols are property of Wizards of the Coast LLC.*
