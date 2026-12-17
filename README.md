# CS230_Operating_Platforms
A software design document for The Gaming Room’s Draw It or Lose It, detailing requirements, design constraints, UML domain model, platform evaluation, and architecture recommendations for expanding an Android game to a multi-platform web application.

# **Project Overview**
This artifact contains the completed software design document and supporting architectural documentation for The Gaming Room’s web-based game application, Draw It or Lose It. It includes an executive summary, requirements, design constraints, domain model (UML class diagram), platform evaluation, and architectural recommendations to move the game from an Android-only app into a multi-platform distributed web environment.

# **Portfolio Reflection**

**1. Client and Software Requirements**

The client was The Gaming Room. They had an Android-only game, Draw It or Lose It (loosely based on Win, Lose, or Draw). They wanted to turn this into a web application that could run on Windows, Mac, Linux, and mobile devices too. Software needed to support multiple concurrent games with multiple teams and players, ensure unique names for every game, team, and player, and maintain only one instance of the game service in memory at any time (unique identifiers and centralized state management).

**2. What I Did Particularly Well**

I did an especially good job of translating business and gameplay requirements into technical design constraints and architectural recommendations. For example, I evaluated Linux, Mac, Windows, and mobile holistically (server hosting costs, licensing fees, responsiveness on the client side vs. server, development tooling, etc.) and recommended Linux as the server platform with standard web technologies for the client side and clearly documented how Singleton/Iterator patterns would solve concurrency/uniqueness problems in the application.

**3. How the Design Document Helped When Writing Code.**

Reading the design document before coding gave me a blueprint for the Java implementation: the UML domain model showed class relationships and inheritance (the Game class should inherit from the Entity class, the team should inherit from the Game, etc.), which made refactoring easier and reduced code duplication. Writing out constraints and design patterns beforehand also made it easier to implement GameService as Singleton and use iterators to enforce uniqueness of names before creating new game or team instances.

**4. What I Would Revise**

If I could change one part of the documentation, I would expand the architectural recommendation with detailed sequence or data-flow diagrams showing how real-time drawing updates and timers travel between the server and multiple types of clients. I would also add more specific cloud cost projections (e.g., egress fees and instance sizing) so that the platform evaluation has numbers behind it.

**5. Interpreting and Implementing User Needs**

I interpreted the needs of the user by taking functional requirements (multi-team play, unique names, and cross-platform access) and gameplay and performance constraints (rapid image rendering, 30-second drawing windows, and guess timers every 15 seconds) into account. These were implemented in the design with scalable client-server REST architecture, responsive HTML/CSS/JavaScript frontends, and backend memory/storage strategies that only keep images from the active round in memory. User needs need to be considered because a technically sound system will fail if it doesn’t provide a fast, consistent, accessible experience across platforms players actually use.

**6. Approach to Software Design and Future Strategies**

I would gather requirements and prioritize them, document constraints, model the domain using UML, assess operating platform trade-offs and design patterns before implementing software. In the future I would continue to iterate on requirements gathering, UML modeling, and architectural trade-off matrices, while also incorporating earlier prototyping, automated testing plans, and security/cloud cost modeling to validate assumptions before full development.
