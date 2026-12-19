# Nimbus

Nimbus is a flight tracker for my wall. When a plane flies overhead, I can glance at the panel to see which flight it is.

A MatrixPortal S3 fetches nearby aircraft from [airplanes.live](https://airplanes.live/) over Wi-Fi and sorts them by distance. The display shows the flight’s callsign and altitude, with route details when available.

The whole display is a single 128×64 LED panel. You set the location and search radius in the firmware, so you can narrow it down to flights passing close to home.

Based on [TheFlightWall OSS](https://github.com/AxisNimble/TheFlightWall_OSS) (Apache-2.0). [Third-party notices](THIRD_PARTY_NOTICES.md)
