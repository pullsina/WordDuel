# WordDuel

A turn-based word game for two players, built with C#, .NET 10, ASP.NET Core and SignalR.

## Project overview

We developed WordDuel as a group project at Newton in spring 2026. The main focus was software testing. We used unit tests, API checks and behaviour-driven UI scenarios to verify game rules and multiplayer flows.

One player creates a room and shares the room code. Players take turns changing one letter of the current word. Each new word must exist in the Swedish word list and cannot be reused in the same round. The game tracks turns, time limits and scores.

## Screenshots

### A match in progress

Both clients show the same current word, word history, countdown and score. The active player can change a letter while the other player waits.

![WordDuel in progress from both players' perspectives](docs/screenshots/gameplay.png)

### Joining a match

The host shares a room code and the second player enters it to join.

![The join dialog and the host's waiting screen](docs/screenshots/join-room.png)

## Tech stack

| Area | Technologies |
| --- | --- |
| Frontend | ASP.NET Core Razor Pages, JavaScript |
| Backend and real-time communication | C#, .NET 10, ASP.NET Core, SignalR |
| Persistence | Entity Framework Core, SQL Server |
| Testing | xUnit, Moq, Postman, Gherkin, Reqnroll, Playwright |

## My contributions

**Anastasiya Litvinkova | Game logic and testing**

- **Game rules.** I worked mainly on turn order, move validation, round outcomes, scoring and timeouts in [MatchService](WordDuel.BLL/GameLogicServices/MatchService.cs).
- **Unit testing.** I wrote [MatchService tests](WordDuel.UnitTests/MatchServiceTests.cs) in xUnit and used Moq to control how the word service responds. This let me test how the game handles accepted and rejected words independently of the dictionary.
- **Multiplayer debugging.** During manual testing with two clients, I investigated an intermittent scoring bug when a turn expired. The waiting client's timer could also send a timeout event. I changed the [client-side timer](WordDuel.UI/wwwroot/js/site.js) so it still displays the countdown for both players while only the active player's client reports the timeout.

## What I learned

Unit tests gave me fast feedback on the game rules. Testing with two clients exposed timing issues that isolated tests could not reproduce. A follow-up test I'd add would let a turn expire and verify that both clients show the same score and that the winner receives exactly one point.

## Getting started

Use the .NET 10 SDK and a local SQL Server instance. The API reads `ConnectionStrings:AppDbConnection` and applies database migrations in Development.

Start the API and UI in separate terminals from the repository root.

```powershell
dotnet run --project WordDuel.API --launch-profile https
dotnet run --project WordDuel.UI --launch-profile https
```

Open [the local game](https://localhost:7057). To play from two devices on the same local network, share the UI address using the host's local IPv4 address and use the room code to join.

Run the unit tests with:

```powershell
dotnet test ./WordDuel.UnitTests/WordDuel.UnitTests.csproj
```

## Team

I developed WordDuel with [Jontiq](https://github.com/Jontiq), [EmilAlexLarsson](https://github.com/EmilAlexLarsson) and [henriksih](https://github.com/henriksih).
