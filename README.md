# Train Reservation System

A railway reservation database with segment-wise seat booking: a berth sold from Delhi to Kota can be sold again from Kota to Mumbai on the same run, but never to two passengers on overlapping legs.

**Planned stack:** PostgreSQL, Spring Boot (Java 21), React

## Status

- [x] Requirements and ER design
- [ ] Normalization write-up
- [ ] Schema and constraints
- [ ] Data generator
- [ ] Booking, cancellation and waitlist
- [ ] Concurrency test
- [ ] Indexing and measurements
- [ ] API and UI

## Documentation

- [Requirements and ER design](docs/01-requirements-and-er.md)
