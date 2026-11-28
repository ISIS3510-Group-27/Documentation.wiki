# 2. Value proposition

## Initial value proposition
SENECApp helps university students discover, create, and grow student communities in one place.

Students who want to join a group can easily find communities based on their interests instead of depending on scattered information from social media, chats, or word of mouth. Students who want to create a new group can also share their idea, find people with similar interests, and measure interest before spending time on a formal registration process.

Unlike alternatives such as WhatsApp groups, Instagram pages, or informal messages between students, SENECApp brings the discovery and creation of university communities into one dedicated platform. This makes groups easier to find, helps new initiatives become visible, and gives students a simpler way to connect with people who share their interests.

## How the implemented features deliver it
| Value promised | Features that deliver it | Sprint |
| --- | --- | --- |
| Discover communities | Discover, search and group details | 2 |
| Find groups matching personal interests | Personalized recommendations and Compare Recommended Groups | 2, 4 |
| Join and participate in groups | Join RSO, Events and event check-in | 2, 3 |
| Create communities | Create RSO | 2, 3 |
| Use the app with unstable connectivity | Saved Events, offline recommendations and local storage | 3, 4 |

## How the business questions support it
| BQ | What it tells us | Who benefits |
| --- | --- | --- |
| BQ1 | Finds screens with more errors/crashes so we can fix them | Students and developers |
| BQ6 | Compares joins from recommendations and search | Students and product team |
| BQ12 | Shows which search filters students use | Students and product team |

## Revenue model
Our proposed model is **institutional subscription**: the university pays for the platform, while students can use its main services without an individual fee. Discovery, student engagement and analytics support the value offered to the institution. **Subscription billing is a proposed business model, not an implemented payment feature.**

## Collected data
| Data | How it is collected | Used for |
| --- | --- | --- |
| Screen visits, errors and crashes | App telemetry / backend analytics | BQ1 and quality improvements |
| Group views and confirmed joins | Backend events with `entry_point` | BQ6 |
| Search and filter interactions | Discover interactions | BQ12 |
| Local performance traces | Android profiling on a physical Xiaomi | Events optimization |

## Initial vs final implementation
The main goal stayed the same: make student communities easier to discover and join. The final implementation includes group creation, events, recommendations, comparison and offline support. Compared with the first idea, it has more features for **participation and informed decisions**, not only discovery. This is a functional prototype; we have not demonstrated real adoption at university scale or implemented subscription payments. The dashboard includes seeded/simulated data, which should not be presented as real student behavior.


Luciana Bacci: 
BQ | Type | Author | Data used | Flow
-- | -- | -- | -- | --
BQ4: Which group profile fields are most related to students saving or joining a group? | 3 | Luciana | group_viewed (with the profile snapshot), group_saved, group_joined | Sustain

