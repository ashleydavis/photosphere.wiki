# History of Photosphere

## 2021

- First talk on Rapid Fullstack Development.

## 2022

- Started writing the book Rapid Fullstack Development.
- **March:** Live streamed frontend development of Photosphere for the book.
- **Easter:** First chapter of Rapid Fullstack Development written.
- **August/September:** Live streamed backend development of Photosphere for the book.

At this stage Photosphere was a vehicle for teaching in the book. It was entirely cloud-based and local-first wasn't yet on the horizon. However, a core design principle was already emerging: reduce the cloud footprint to minimize the cloud spend. 

I hoped to use Photosphere for myself in the future - but with minimal cost. This meant no microservices, and as much work as possible (such as generating thumbnails) was offloaded to the frontend and executed on the user's own computer rather than paying the compute to do it in the backend.

## 2023

- Continued work on example code for the book.
- Prototypes:
  - iOS and Android file scanning.
  - Styling prototype that started the current visual style.

At the end of 2023 Photosphere was still primarily a book project, with some early mobile and styling prototypes pointing toward what it might become.

## 2024

- **February:** 
  - 100k photo demo demonstrated that Photosphere can handle 100k+ media files with no backend database, all metadata stored in S3 and searched in-memory in the client.
  - MongoDB eliminated from the 100k demo all metadata moved to S3. This is essentially when I started the crazy mission to build my own peer to peer database.
- **March:** Photosphere development really kicked off as a personal project. I always wanted software like this for myself to manage my huge photo collection. Cloud-based SaaS software just doesn't cut it and I wanted to control the storage myself. 
- **August:** New architecture idea: make Photosphere peer-to-peer with the server acting only as a communication hub, with assets stored on the client rather than the server. The full/partial node concept was central to this idea: mobile and web clients hold a partial copy of the database while the desktop maintains a full copy. Merkle trees had been on the radar for a while, but after various prototypes they emerged here as the core data structure underpinning the database. Also introduced at this time: the block graph, a git-commit-style append-only graph of database updates used to synchronise between devices without conflicts. This was the final evolution of the server-based approach. By mid-2025 the server would be dropped entirely in favour of local-first and a no-server approach.
- **August+:** Spent months prototyping and experimenting with using a broker on the public internet to synchronize the block graph between devices (and hence the database state derived from it). This idea was eventually abandoned in favour of using shared cloud storage as the sync mechanism.

At the end of 2024 Photosphere had become a serious personal project: MongoDB was gone, all the data was on S3, and months had been spent trying to figure out how to sync databases between devices.

## 2025

- **Start of year:** Manning dropped the contract for Rapid Fullstack Development; the book was renamed *The Feedback Driven Developer*.
- **February:** Encryption prototyped: public/private key validation and encryption experiments, followed by a hybrid encryption prototype. This work fed directly into adding encryption to Photosphere.
- **February-May:** Months of prototyping to figure out how to build and manage a custom database: BSON records, sort indexes, with a Merkle tree as the backbone.
- **April:** 
  - Epiphany: build it out just with CLI tools first, later add the Photosphere GUI. 
  - CLI tool built as a Bun single-exe app, with the frontend UI embedded in it. 
  - Optional encryption at rest: assets in cloud storage can be encrypted, decrypted on read using a private key.
- **June:** The server is no longer required. Apps connect directly to cloud storage, each maintaining its own local copy and syncing via shared storage (NAS or cloud).
- **June:** First implementation of database replication (one-way copy of files and BSON database). 
- **July:** Value proposition crystallised: Photosphere is the spiritual successor to Picasa, local and private, but it goes much further with end-to-end encryption, a custom Git-style database, and a fully distributed architecture with no server required.
- **November:** 
  - Background workers first added to the CLI. 
  - Bidirectional sync of files and BSON database completed.
  - Block graph abandoned: Merkle trees alone proved simpler and the block graph would have required storing ever-growing immutable blocks in cloud storage.

At the end of 2025 Photosphere was a working CLI tool with encrypted local-first storage, full database replication, and bidirectional sync. No server required.

## 2026

- **Start of year:** Manning dropped the contract for *The Feedback Driven Developer* and it has returned to being self-publishing.
- **January:** 
  - Server and Docker image dropped in favour of a fully local-first implementation. 
  - Embedded UI dropped from the CLI. 
  - Photosphere is becoming truly local-first: desktop and mobile clients each hold a partial local database and sync via a full remote database in the cloud.
  - Work began on a cross-platform Electron app for Photosphere, the first proper GUI.
- **February:** Encrypt and decrypt commands added. Support for re-encrypting and partially encrypted databases.
- **March:** Major overhaul of encryption code: streaming encryption and support for partially encrypted databases.
- **April:** 
  - OS keychain vault for storing secrets. 
  - Secure sharing of encrypted database credentials over local network (wired and wifi).
- **August**
  - Commenced implemementation of the mobile versions (Android and iOS) of Photosphere.
    - This went well except to get the existing TypeScript background tasks working on mobile I had to introduce two separate JavaScript virtual machines to cover each of Android and iOS because I couldn't just run background JavaScript tasks in the WebUI, I actually had to run background tasks on the device where JavaScript wasn't supported, hence the introduction of 3rd party JS VMs. It seemed very risky to introduce new 3rd party components here except for the fact that AI was doing the work. I pushed this very far and got it 95% working, but along the way I decide it might be better to aim for a common native implementation for background tasks on all platforms and thus remove the risk and performance issues in running 3rd party JS VMs on mobile devices.
    - Epiphany: Could every platform just depend on the CLI tool? Can the CLI tool be implemented natively on Zig?
      - No, the mobile apps can't depened on some kind of packaged CLI tool. Would have been good if this worked though because the CLI tool is much easier to test than desktop or mobile apps.
    - Revised epiphany: All platforms could depend on a shared Zig library! This makes it much easier to test the core code once and have it work on all platforms, even ones like mobile where it's a bit harder to test.
- **September**
  - I am now considering native implementation on all platforms in Zig:
    - All major Photosphere tasks will be ported to Zig
      - The core code (CLI commands and background tasks are ported to Zig and be faithful to and comparable with the TypeScript code).
    - Reasons for Zig:
      - Zig is more deterministic and can be tested using a form of determinitistic simulation testing.
      - Zig is closer to the metal and will perform much better on mobile.
        - It will eliminiate the JavaScript that was 
      - Zig is simple which I like and reads well compare to TypeScript.
      - C libraries for Imagemagick and Ffmpeg can be directly integrated which means I can strip the external tools.
    - If I could implement my own Capacitor-style framework (native projects, zig core, webview for UI) I can achieve a much smaller desktop builds and have one framework for all platfroms.
      - The UI stays as TypeScript preserving the UI investment so far.
    - Much of this is (as always) not achieveable without AI (because its too much work for one person, but that has been true for the last couple of years as I have ramped up my use of AI coding).
      
As of mid-2026 Photosphere has a cross-platform Electron desktop app, full encryption with OS keychain integration, bidirectional sync via cloud storage, and secure local network credential sharing. A fully local-first system with no required server.

Towards the end of 2026 Photosphere might me moving to Zig for all platforms with some native code per platform (e.g. Swift, Kotlan). The user-interface remains web based and implemented in TypeScript.
