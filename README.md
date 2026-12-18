# Emmanuel Salunga

**Full-stack engineer, software architect, and tech lead. Currently building [ZEUtopia](https://zeutopia.com/).**

I work across product design, application architecture, and delivery. ZEUtopia is a modular platform for business, everyday life, and play. The products below are development builds or previews, not production releases.

[![Official Ironhold illustration: two tanks approach a bunker beside a canal](https://ironhold.zeutopia.com/ironhold/discovery/crossroads.webp)](https://ironhold.zeutopia.com/)

**Try two previews:** [Ironhold](https://ironhold.zeutopia.com/), a browser tank campaign, and [Communication Board](https://communication-board.zeutopia.com/), which uses picture tiles for everyday phrases in English and Tagalog.

## ZEUtopia product catalogue

| Area | Products and systems |
| --- | --- |
| **Business and commerce** | [Places](https://places.zeutopia.com/) for rentals and property operations; [Operations](https://operations.zeutopia.com/) for orders, inventory and fulfillment; [Market](https://market.zeutopia.com/) for marketplace listings; [Jobs](https://jobs.zeutopia.com/) for work opportunities; [Foods](https://foods.zeutopia.com/) for dishes, menus and food providers. |
| **Everyday tools** | [Utilities](https://utilities.zeutopia.com/) brings together [Communication Board](https://communication-board.zeutopia.com/) for picture-based communication, [Bookings & Queues](https://bookings.zeutopia.com/) for appointments and walk-ins, and [Food Planning](https://food-planning.zeutopia.com/) for recipes, meal plans and groceries. |
| **Reading and community** | [Books](https://books.zeutopia.com/) includes illustrated fiction, comics, practical guides and cookbooks. [Social](https://social.zeutopia.com/) covers private conversations, invitations and the inbox. |
| **Shared platform** | [Portal](https://zeutopia.com/), [Account Center](https://zeutopia.com/account), [Credits](https://zeutopia.com/credits), Web Wallet, Core API, [Help & Feedback](https://zeutopia.com/support), and Games Account. Products share these capabilities where supported while keeping independent data and release boundaries. |

## ZEUtopia Games

[Games Portal](https://games.zeutopia.com/) is the entry point for standalone titles and collections.

| Genre | Standalone games and previews |
| --- | --- |
| **Action and adventure** | [Ironhold](https://ironhold.zeutopia.com/), [Orbital Lance](https://orbital-lance.zeutopia.com/), [Riftwing](https://riftwing.zeutopia.com/), [Wardenveil](https://wardenveil.zeutopia.com/), [After the Last Departure](https://after-departure.zeutopia.com/), [The Bell Below](https://bell-below.zeutopia.com/), [Tsunami Warrior](https://tsunami-warrior.zeutopia.com/). |
| **Strategy, farming and puzzles** | [Corebound](https://corebound.zeutopia.com/), [Districts](https://districts.zeutopia.com/), [Battle Board](https://battle-board.zeutopia.com/), [Domain Fall](https://domain-fall.zeutopia.com/), [Root & Rain](https://plants.zeutopia.com/), [Wonders](https://wonders.zeutopia.com/). |

<details>
<summary><strong>Explore all eight game collections</strong></summary>

| Collection | Titles |
| --- | --- |
| [Arcade](https://arcade.zeutopia.com/) | Emberbeat, Bramblebell, Rainwheel Rescue, Lantern Relay, Pearl Chase, Wildstep, Farm Boy Peekaboo, Puffwing |
| [Play Coin Games](https://coin-games.zeutopia.com/) | Glimmervault (Zodiac Mines), Color Game, Pond Pitch, Sleeping Dragon. Play coins have no cash value. |
| [Strategy Games](https://strategy-games.zeutopia.com/) | Underleaf Rivals, Slime Conquest |
| [Role-Playing Games](https://role-playing-games.zeutopia.com/) | Graveglow |
| [Board Games](https://board-games.zeutopia.com/) | Crown Capture (Filipino Dama and English Checkers), Chess, Reversi |
| [Card Games](https://card-games.zeutopia.com/) | Tongits, Lucky 9, Klondike Solitaire |
| [Puzzle Games](https://puzzle-games.zeutopia.com/) | Memory Match, Tile Merge, Whisker Grove, Sudoku, Minesweeper, Block Puzzle, Glassfall, Word Guess, Wordbinder |
| [Game Night](https://game-night.zeutopia.com/) | Bingo, Spin Wheel, Raffle Draw, Trivia, Million Point Climb |

</details>

## Technology I use

| Layer | Stack and purpose |
| --- | --- |
| **Web and UI** | TypeScript, JavaScript, React, Next.js App Router, HTML and CSS; shared components across independently deployable apps. Leaflet supports mapping in Places. |
| **Services and data** | Node.js and Fastify APIs, PostgreSQL with the pg driver, and S3-compatible object storage through the AWS SDK. Account work uses WebAuthn, JOSE and Nodemailer where applicable. |
| **Browser games and local apps** | Phaser, browser graphics and Web Audio, browser-local saves, and progressive web app packaging. I choose TypeScript, Web Workers, or WebAssembly based on the workload, rather than making every game use the same runtime. |
| **Wallet and payments development** | EVM integrations with ethers.js and viem; browser wallet storage uses IndexedDB. XSC on Base is development work, not a claim of live checkout availability. |
| **Books and artwork** | Sharp for image processing; PDFKit and fontkit for book and PDF workflows. |
| **Build and deployment** | pnpm workspaces, Turborepo, TypeScript build checks, tsx and Node.js tooling; Docker and Docker Compose, Caddy, DigitalOcean, and Firebase Hosting development and test targets. Firebase App Hosting and Google Cloud Run are configured for selected connected test targets. |
| **Engineering workflow** | Git, GitHub, and Codex-assisted development; product-owned documentation and separate development and test release checks. |
| **Prior experience** | C#/.NET, Angular, AWS, Google Cloud, Azure DevOps, and blockchain work across XRPL, EVM and Stellar. |

### One decision behind the games

I keep detailed artwork and lore on the companion pages rather than making the game load them to start a session. Players get the essentials while playing and can explore the world in more depth afterward.
