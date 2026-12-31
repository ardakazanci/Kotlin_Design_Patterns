# Behavioral Design Patterns in Kotlin

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/Kotlin_Design_Patterns?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

Small, runnable Kotlin examples of three behavioral design patterns.

| Pattern | Example | What it shows |
|---|---|---|
| Observer | [`Observer.kt`](src/behavioralpatterns/observer/Observer.kt) | Listeners notified through `Delegates.observable` when a text changes |
| Strategy | [`Strategy.kt`](src/behavioralpatterns/observer/Strategy.kt) | Text formatting strategies passed as lambdas |
| Strategy | [`Strategy2.kt`](src/behavioralpatterns/observer/Strategy2.kt) | Payment methods behind a `PaymentStrategy` interface |
| Command | [`Command.kt`](src/behavioralpatterns/observer/Command.kt) | Orders queued and processed as commands |
| Command | [`Command2.kt`](src/behavioralpatterns/observer/Command2.kt) | A remote control that turns a TV on and off |

## Run it

Open the project in IntelliJ IDEA and run the `main` function in any of the files.

## License

[MIT](LICENSE)
