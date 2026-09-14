# Architecture

The public architecture is documented on the [Umliva website](https://umliva.github.io/). It includes living Screen Flow and Data Flow Mermaid diagrams.

The Android app is planned as native Kotlin/Jetpack Compose with a pure-Kotlin deterministic domain core. Original documents are immutable and content-addressed; extracted, confirmed and derived values retain provenance.

The device is the local trust boundary. Google Play Billing, optional sign-in, opt-in telemetry and user-selected sharing are external boundaries. Case content does not flow to Firebase.