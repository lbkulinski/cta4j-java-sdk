# cta4j Java SDK

[![Maven Central](https://img.shields.io/maven-central/v/com.cta4j/cta4j-java-sdk)](https://central.sonatype.com/artifact/com.cta4j/cta4j-java-sdk)
[![Build & Test](https://github.com/lbkulinski/cta4j-java-sdk/actions/workflows/merge.yaml/badge.svg?branch=main)](https://github.com/lbkulinski/cta4j-java-sdk/actions/workflows/merge.yaml)
[![Javadoc](https://javadoc.io/badge2/com.cta4j/cta4j-java-sdk/javadoc.svg)](https://javadoc.io/doc/com.cta4j/cta4j-java-sdk)
![Java Version](https://img.shields.io/badge/Java-21%2B-orange)
[![License](https://img.shields.io/github/license/lbkulinski/cta4j-java-sdk)](LICENSE)
[![Discord](https://img.shields.io/discord/1487848652444668085?logo=discord)](https://discord.gg/gNWjXZAhge)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-support-yellow?logo=buymeacoffee)](https://buymeacoffee.com/cta4j)

A lightweight Java SDK for interacting with the [Chicago Transit Authority (CTA)](https://www.transitchicago.com/) APIs — Train Tracker, Bus Tracker, and Customer Alerts.  

Built for simplicity, reliability, and minimal external dependencies.

---

## 🏙️ Overview

`cta4j-java-sdk` provides a clean, type-safe interface for accessing CTA's public transit data.  
It wraps the official Train Tracker, Bus Tracker, and Customer Alerts APIs with intuitive Java models and error
handling.

**Features:**
- Simple, dependency-light HTTP client (uses Apache HttpClient 5)
- DTOs modeled as Java records
- Works with the **Train Tracker**, **Bus Tracker**, and **Customer Alerts** APIs

---

## 🔑 Getting API Keys

You'll need a free API key from CTA to use the Train Tracker or Bus Tracker APIs. The Customer Alerts API is
unauthenticated and needs no key.

- **Train Tracker API** → [Apply here](https://www.transitchicago.com/developers/traintrackerapply/)
- **Bus Tracker API** → [Apply here](https://www.transitchicago.com/developers/bustracker/)
- **Customer Alerts API** → No API key is needed

After applying, you'll receive an API key by email. Keep it safe — you'll use it when initializing the client.

---

## ⚙️ Installation

### Maven
```xml
<dependency>
    <groupId>com.cta4j</groupId>
    <artifactId>cta4j-java-sdk</artifactId>
    <version>8.0.2</version>
</dependency>
```

### Gradle (Kotlin DSL)
```kotlin
implementation("com.cta4j:cta4j-java-sdk:8.0.2")
```

---

## 🧩 Example Usage

### Fetch upcoming train arrivals for a station

```java
import com.cta4j.train.TrainApi;
import java.time.Duration;

public final class Application {
    public static void main(String[] args) {
        TrainApi trainApi = TrainApi.builder("TRAIN_API_KEY")
                                    .build();

        trainApi.arrivals()
                .findByMapId("41320")
                .forEach(arrival -> System.out.printf(
                    "%s-bound %s Line train is arriving at %s in %d minutes%n",
                    arrival.destinationName(),
                    arrival.line(),
                    arrival.stationName(),
                    Duration.between(arrival.predictionTime(), arrival.arrivalTime())
                            .toMinutes()
                ));

        // Example output:
        // Loop-bound BROWN Line train is arriving at Belmont in 2 minutes
        // Howard-bound RED Line train is arriving at Belmont in 2 minutes
        // Howard-bound RED Line train is arriving at Belmont in 4 minutes
        // Kimball-bound BROWN Line train is arriving at Belmont in 9 minutes
        // 95th/Dan Ryan-bound RED Line train is arriving at Belmont in 10 minutes
        // ...
    }
}
```

### Fetch upcoming bus arrivals for a stop

```java
import com.cta4j.bus.BusApi;
import java.time.Duration;
import java.time.Instant;

public final class Application {
    public static void main(String[] args) {
        BusApi busApi = BusApi.builder("BUS_API_KEY")
                              .build();

        busApi.predictions()
              .findByRouteIdAndStopId("22", "1828")
              .forEach(prediction -> System.out.printf(
                  "%s-bound bus is arriving at %s in %d minutes%n",
                  prediction.destination(),
                  prediction.stopName(),
                  Duration.between(Instant.now(), prediction.arrivalTime())
                          .toMinutes()
              ));

        // Example output:
        // Harrison-bound bus is arriving at Clark & Belmont in 1 minutes
        // Harrison-bound bus is arriving at Clark & Belmont in 26 minutes
    }
}
```

### Fetch detailed alerts for a route

> **Note:** `AlertApi` requires no API key — the CTA Customer Alerts API is unauthenticated.

```java
import com.cta4j.alert.AlertApi;

public final class Application {
    public static void main(String[] args) {
        AlertApi alertApi = AlertApi.builder()
                                    .build();

        alertApi.detailedAlerts()
                .findByBusRouteId("70")
                .forEach(alert -> System.out.printf(
                    "Alert ID: %s%nDescription: %s%nFrom: %s%nTo: %s%n%n",
                    alert.id(),
                    alert.shortDescription(),
                    alert.startTime(),
                    alert.endTime()
                ));

        // Example output:
        // Alert ID: 114946
        // Description: EB #70 buses will operate via Division, Wells, Oak, and Dearborn. WB buses will operate via Clark, Oak, Wells, and Division.
        // From: 2026-08-01T12:30:00Z
        // To: 2026-08-01T22:00:00Z
        // ...
    }
}
```

### List all train stations

> **Note:** `StationsApi` requires no API key — station data comes from the City of Chicago Data Portal rather than
> the Train Tracker API.

```java
import com.cta4j.train.station.StationsApi;

public final class Application {
    public static void main(String[] args) {
        StationsApi stationsApi = StationsApi.builder()
                                             .build();

        stationsApi.list()
                   .forEach(station -> System.out.printf(
                       "%s (%s)%n",
                       station.name(),
                       station.stopId()
                   ));
    }
}
```

---

## 🧠 Design Goals

- **Dependency-light**: no Spring, Feign, or Lombok
- **Modern Java**: uses records and Apache HttpClient 5
- **Framework-agnostic**: works in any Java 21+ project

---

## 🛠️ Planned Improvements

- Implement caching for frequently requested data
- Add asynchronous request support

Have ideas? Feel free to open an issue or submit a PR!

---

## 🧾 License

This project is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).  
Copyright © 2026 Logan Bailey Kulinski.

---

## 🗺️ Links

- [Train Tracker API key request](https://www.transitchicago.com/developers/traintrackerapply/)
- [Bus Tracker API key request](https://www.transitchicago.com/developers/bustracker/)
- [CTA Developer Resources](https://www.transitchicago.com/developers/)
- [Project Website](https://cta4j.com)
- [Javadoc](https://javadoc.io/doc/com.cta4j/cta4j-java-sdk/latest/index.html)

---

*Built with ❤️ by [Logan Kulinski](https://lbku.net)*
