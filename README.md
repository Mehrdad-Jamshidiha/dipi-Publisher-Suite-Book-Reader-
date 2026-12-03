<div align="center">

  <h1>dipi</h1>
  <p><b>Decentralized, Zero-Knowledge Digital Publishing &amp; Content Protection</b></p>

  <p>
    <img src="https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge" alt="License" />
    <img src="https://img.shields.io/badge/Platform-Android%20%7C%20Windows-green.svg?style=for-the-badge" alt="Platforms" />
    <img src="https://img.shields.io/badge/Cryptography-AES--256--GCM-red.svg?style=for-the-badge" alt="Cryptography" />
    <img src="https://img.shields.io/badge/Infrastructure-Federated%20Edge%20(Free)-orange.svg?style=for-the-badge" alt="Infrastructure" />
  </p>

  <p>
    <i>An autonomous publishing suite and offline secure reader built to protect author rights, eliminate digital censorship, and respect reader privacy.</i>
  </p>

  <p>
    <a href="#overview">Overview</a> •
    <a href="#architecture">Architecture</a> •
    <a href="#how-it-works">How It Works</a> •
    <a href="#routing">Federated Routing</a> •
    <a href="#security">Security Model</a> •
    <a href="#features">Feature Matrix</a> •
    <a href="#censorship">Censorship Impact</a>
  </p>

</div>

<hr />

<h2 id="overview">📖 Overview</h2>

<p>
  <b>dipi</b> is an open, privacy-first digital rights management (DRM) and e-book delivery ecosystem. It empowers independent authors, translators, and educators to distribute protected digital books (PDF and EPUB) without technical intermediaries, platform commissions, or identity disclosure.
</p>

<p>
  Traditional publishing platforms enforce corporate lock-in, track reading habits, demand banking details, and comply with state censorship boards. <b>dipi</b> replaces this model with decentralized verification, military-grade client encryption, and hardware-level content containment.
</p>

<h3>Core Ecosystem Components:</h3>
<ul>
  <li>
    <b>dipi Reader (Android):</b> A secure, offline e-book reader that isolates books into private storage, blocks screen recording, and renders reflowable EPUBs and vector PDFs.
  </li>
  <li>
    <b>dipi Publisher Suite (Windows):</b> A local desktop tool that standardizes Dublin Core metadata, embeds cover art, locally encrypts manuscripts, and publishes activation batches.
  </li>
  <li>
    <b>dipi Edge Node (Cloudflare Serverless):</b> A zero-cost, stateless verification gateway that checks and burns activation keys in under one second.
  </li>
</ul>

<hr />

<h2 id="architecture">🏛 System Architecture</h2>

<p>
  The architecture relies on an uncoupled, zero-trust design. Plaintext books never touch the public internet; the edge nodes remain completely blind to publisher identities, and reader devices operate completely offline after a one-time activation.
</p>

<pre>
┌────────────────────────────────────────────────────────┐
│                 dipi Publisher Suite                   │
│               (Windows Desktop Station)                │
├────────────────────────────────────────────────────────┤
│ • Enforces Dublin Core metadata &amp; EPUB cover injection │
│ • Locally encrypts PDF/EPUB to .enc using AES-256-GCM  │
│ • Preserves identity via Book Profile JSON             │
│ • Batch-registers activation keys to Edge Node         │
└──────────────┬───────────────────────────────┬─────────┘
               │                               │
               │ Uploads .enc                  │ Registers Keys
               ▼                               ▼
┌──────────────────────────────┐    ┌─────────────────────────────────┐
│     Public File Storage      │    │         dipi Edge Node          │
│ (Dropbox / Web Host / Cloud) │    │  (Serverless Cloudflare Worker) │
├──────────────────────────────┤    ├─────────────────────────────────┤
│ • Holds encrypted .enc files │    │ • Blind key storage (No listing)│
│ • Plaintext never touches web│    │ • Atomic check &amp; burn on redeem │
│ • Replaced on book updates   │    │ • Gated write via Publish Secret│
└──────────────┬───────────────┘    └────────────────┬────────────────┘
               │                                     │
               │ Streams .enc binary                 │ 1-Second handshake
               │                                     │ (Returns content key)
               ▼                                     ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         dipi Reader App                             │
│                         (Android Client)                            │
├─────────────────────────────────────────────────────────────────────┤
│ • Dynamic federated routing: resolves publisher destination node    │
│ • Decrypts payload in RAM &amp; saves to private internal sandbox       │
│ • Activates hardware screen capture blocker (FLAG_SECURE)           │
│ • Reads 100% offline forever with bookmarks, progress, and updates  │
└─────────────────────────────────────────────────────────────────────┘
</pre>

<hr />

<h2 id="how-it-works">🔄 How It Works</h2>

<details open>
  <summary><b>Phase 1: Initial Book Packaging &amp; Encryption</b></summary>
  <ul>
    <li>
      <b>Metadata Enforcement:</b> The author selects a book file (<code>.pdf</code> or <code>.epub</code>) and provides mandatory Dublin Core metadata: Title (<code>dc:title</code>), Writer/Author (<code>dc:creator</code>), Subject (<code>dc:subject</code>), Translator (<code>dc:contributor</code>), and Publisher (<code>dc:publisher</code>).
    </li>
    <li>
      <b>Cover &amp; RTL Ingestion:</b> For EPUBs, a cover image is selected and embedded directly into the package manifest, setting reading progression to Right-to-Left (<code>page-progression-direction="rtl"</code>) if Persian/RTL is enabled.
    </li>
    <li>
      <b>Local Encryption:</b> The suite assigns a random 12-character alphanumeric Book ID and generates a fresh 256-bit AES Content Key. It encrypts the book into a binary <code>.enc</code> file and exports a local <code>[book_id]_profile.json</code>.
    </li>
    <li>
      <b>Static Hosting:</b> The author uploads the encrypted <code>.enc</code> file to any standard web host or cloud storage (e.g. Dropbox, private web host) to obtain a direct link.
    </li>
  </ul>
</details>

<br />

<details open>
  <summary><b>Phase 2: Key Generation &amp; Edge Registration</b></summary>
  <ul>
    <li>
      <b>Batch Generation:</b> The author specifies the quantity of keys to generate (minimum 500 keys) and provides the hosted <code>.enc</code> download link.
    </li>
    <li>
      <b>Protected Dispatch:</b> The suite connects to the publisher's Edge Node, validates authorization via a private header token (<code>X-Publish-Secret</code>) to prevent unauthorized database spam, and registers the batch in parallel chunks.
    </li>
    <li>
      <b>Key Export:</b> The desktop tool exports a clean <code>keys.txt</code> list ready for distribution to buyers.
    </li>
  </ul>
</details>

<br />

<details open>
  <summary><b>Phase 3: Direct Monetization &amp; Distribution</b></summary>
  <ul>
    <li>
      Authors sell codes directly through independent channels—such as peer-to-peer cryptocurrency (Litecoin / LTC), automated Telegram dispensary bots, or web stores.
    </li>
    <li>
      No platform takes a percentage cut, freezes merchant payouts, or holds funds in escrow.
    </li>
  </ul>
</details>

<br />

<details open>
  <summary><b>Phase 4: Reader Activation &amp; Offline Reading</b></summary>
  <ul>
    <li>
      <b>Code Input:</b> The reader opens <b>dipi Reader</b> on Android and inputs their code (formatted as <code>BOOK-XXXX-XXXX</code> or <code>publisher:BOOK-XXXX-XXXX</code>).
    </li>
    <li>
      <b>Atomic Validation:</b> The application resolves the target publisher server, checks the key, and burns it (<code>used = true</code>) in a single one-second handshake.
    </li>
    <li>
      <b>Decryption to Sandbox:</b> The application downloads the <code>.enc</code> payload, decrypts it directly in memory using the Content Key, and writes the file into the device's isolated application sandbox.
    </li>
    <li>
      <b>Permanent Offline Access:</b> The book is permanently indexed into the local digital shelf. The device can disconnect from the internet indefinitely.
    </li>
  </ul>
</details>

<br />

<details open>
  <summary><b>Phase 5: Edition Updates &amp; Revisions</b></summary>
  <ul>
    <li>
      <b>Identity Preservation:</b> When an author updates a book or corrects errata, they load their existing <code>[book_id]_profile.json</code> into the desktop tool.
    </li>
    <li>
      <b>In-Place Re-Encryption:</b> The tool locks the original Book ID and Content Key, applies metadata fixes to the revised file, and generates an updated <code>.enc</code> payload.
    </li>
    <li>
      <b>In-Place Replacement:</b> The author replaces the old <code>.enc</code> file on their storage provider under the exact same URL.
    </li>
    <li>
      <b>Seamless Distribution:</b> Unsold keys continue to work out of the box for new buyers. Existing readers can tap <b>Check for Updates</b> inside the app; the app verifies remote file changes, downloads the updated payload, and decrypts it with the stored key without requiring a new code.
    </li>
  </ul>
</details>

<hr />

<h2 id="routing">🌐 Federated Routing Protocol</h2>

<p>
  <b>dipi</b> eliminates reliance on a central server through <b>Self-Describing Federated Keys</b>. The activation key itself contains the destination pointer:
</p>

<pre>
       ┌────────── Publisher Domain / Subdomain Handle
       │           (e.g., "alice", "horizon-press", "drm.domain.com")
       │
   [alice] : [BOOK-7K9A-4M2P-9X1B]
                  │
                  └─────── Cryptographic Activation Key
</pre>

<ul>
  <li>
    <b>Default Shared Network:</b> Keys without a prefix (e.g. <code>BOOK-XXXX-XXXX</code>) verify against the default fallback community edge node.
  </li>
  <li>
    <b>Publisher Subdomain:</b> Keys with a handle (e.g. <code>alice:BOOK-XXXX-XXXX</code>) dynamically route verification requests to <code>https://book-drm.alice.workers.dev</code>.
  </li>
  <li>
    <b>Custom Domain:</b> Keys containing domain periods (e.g. <code>drm.custompress.com:BOOK-XXXX-XXXX</code>) route to custom-hosted endpoints.
  </li>
</ul>

<hr />

<h2 id="security">🛡 Security &amp; Anti-Piracy</h2>

<p>
  <b>dipi</b> protects creative intellectual property through defense-in-depth:
</p>

<table>
  <thead>
    <tr>
      <th align="left">Security Layer</th>
      <th align="left">Technical Mechanism</th>
      <th align="left">Protection Guarantee</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Data in Transit</b></td>
      <td>AES-256-GCM Authenticated Encryption</td>
      <td>Publicly hosted <code>.enc</code> files are cryptographic noise. Leaking the download link exposes zero readable content.</td>
    </tr>
    <tr>
      <td><b>Data at Rest</b></td>
      <td>Android Application Sandbox (<code>context.filesDir</code>)</td>
      <td>Decrypted books reside in isolated internal memory governed by Linux kernel UID boundaries, inaccessible to file explorers and USB transfers.</td>
    </tr>
    <tr>
      <td><b>Hardware Screen Defense</b></td>
      <td>Surface Buffer Locking (<code>FLAG_SECURE</code>)</td>
      <td>Hardware compositor blanks out protected views. Screenshots, screen recorders, casting, and recent-app previews produce solid black frames.</td>
    </tr>
    <tr>
      <td><b>Anti-Sharing</b></td>
      <td>Single-Use Atomic Key Burning</td>
      <td>Keys are permanently marked as redeemed upon initial activation. Sharing a used key results in immediate rejection.</td>
    </tr>
    <tr>
      <td><b>Tamper Resistance</b></td>
      <td>Cryptographic Auth Tag Validation</td>
      <td>Modifying even a single byte of an encrypted book causes decryption to fail automatically.</td>
    </tr>
    <tr>
      <td><b>Edge DoS Defense</b></td>
      <td>Private Header Token (<code>X-Publish-Secret</code>)</td>
      <td>Database write endpoints require publisher authentication, preventing competitors or bots from exhausting database quotas.</td>
    </tr>
    <tr>
      <td><b>Non-Enumerable Storage</b></td>
      <td>Blind Point Lookups</td>
      <td>The edge database contains no directory listing API. Attackers cannot enumerate, scrape, or view active book keys.</td>
    </tr>
  </tbody>
</table>

<hr />

<h2 id="features">⚡ Comprehensive Feature Matrix</h2>

<table>
  <thead>
    <tr>
      <th width="50%" align="left">📱 For Readers</th>
      <th width="50%" align="left">💻 For Authors &amp; Publishers</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>
        <b>Dual Format Engine:</b><br />
        • High-resolution, vector-scaled PDF viewing with smooth rendering.<br />
        • Reflowable EPUB e-books with cover art and dynamic typography.
      </td>
      <td>
        <b>Zero Platform Overhead:</b><br />
        $0 hosting and delivery costs using free, cardless serverless edge infrastructure.
      </td>
    </tr>
    <tr>
      <td>
        <b>Reading Utilities:</b><br />
        Automatic progress saving per book, persistent bookmarks, chapter navigation, and layout adjustments.
      </td>
      <td>
        <b>Automated Node Deployment:</b><br />
        1-click setup assistants deploy complete edge nodes in seconds without terminal commands.
      </td>
    </tr>
    <tr>
      <td>
        <b>Persian &amp; RTL First-Class Support:</b><br />
        Native support for Persian (<code>fa</code>), Arabic, and RTL scripts with proper alignment and reversed page-turn mechanics.
      </td>
      <td>
        <b>Direct Sales Independence:</b><br />
        Compatible with direct cryptocurrency (Litecoin / LTC) distribution, Telegram stores, and web shops.
      </td>
    </tr>
    <tr>
      <td>
        <b>Verified Translation Credits:</b><br />
        Displays verified Translator credits (<code>dc:contributor</code>) alongside primary author information.
      </td>
      <td>
        <b>Dublin Core Metadata Engine:</b><br />
        Standardizes Title, Author, Subject, Translator, and Publisher attributes directly within the file binary.
      </td>
    </tr>
    <tr>
      <td>
        <b>100% Offline Autonomy:</b><br />
        Reading, navigation, and bookmarks require zero network connectivity after the 1-second activation.
      </td>
      <td>
        <b>Automated Cover Injection:</b><br />
        Injects cover images with full EPUB 2 and EPUB 3 compatibility tags automatically.
      </td>
    </tr>
    <tr>
      <td>
        <b>Absolute Privacy:</b><br />
        No account creation, no reading activity tracking, and no background telemetry.
      </td>
      <td>
        <b>Safe Edition Management:</b><br />
        Re-encrypt revised editions without invalidating existing customer licenses or unsold codes.
      </td>
    </tr>
    <tr>
      <td>
        <b>Seamless Updates:</b><br />
        Check for updates and download revised editions with a single tap.
      </td>
      <td>
        <b>Anonymous Operations:</b><br />
        No platform registration or identity disclosures required to generate and distribute books.
      </td>
    </tr>
  </tbody>
</table>

<hr />

<h2 id="censorship">🌍 Censorship Resistance &amp; Self-Publishing</h2>

<p>
  In environments where state censorship boards, mandatory distribution licenses, and nationwide internet filtering limit freedom of expression, <b>dipi</b> provides an alternative publishing path:
</p>

<ul>
  <li>
    <b>No Censorship Choke Points:</b> Removing centralized publishing hubs prevents authorities from banning an author or shutting down distribution with a single takedown request.
  </li>
  <li>
    <b>Surveillance-Free Access:</b> Because reading happens offline in an isolated sandbox, readers cannot be tracked through network analysis or remote reading logs.
  </li>
  <li>
    <b>Infrastructure Resilience:</b> Edge nodes hosted on global networks bypass regional domain blocking, while federated routing allows authors to switch infrastructure without changing reader software.
  </li>
  <li>
    <b>Direct Author Sustainability:</b> By pairing protected digital distribution with direct, peer-to-peer payments (such as Litecoin), authors and translators can support themselves without depending on state-sanctioned publishing houses or commercial platforms.
  </li>
</ul>

<hr />

<h2>📄 License</h2>

<p>
  This project is distributed under the <b>MIT License</b>.
</p>
