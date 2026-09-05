# D67: `docs/SWARM_TESTING.md` reconciled with D66's single container - privilege level becomes an explicit test parameter (\"access bands\")

- **Area:** `ops`
- **Status:** `completed`
- **Canonical Source:** GitKB `wackypub/decisions/ops/d67-docs-swarm-testing-md-reconciled.md`

---

Implemented in `docs/SWARM_TESTING.md`.

**The problem, found during D66 review**: `docs/SWARM_TESTING.md` (the swarm-based security-testing methodology behind `files-rw`'s pen-test reports and similar) references the now-deleted `scripts/run_container.sh`/`init_container_env.sh`/`destroy_container.sh` and the `main`/`sub1`/`sub2` pattern as its documented setup mechanism - all removed by D66. It also states outright that "the container runs as root, so anything the swarm creates in the bind-mounted host workspace... ends up root-owned on the host," describing the old container's root-by-default behavior as an accepted, load-bearing property, not just an incidental annoyance - now stale, since D65 made the container non-root by default.

**Resolved: swarm testing uses the same single director-based container, no separate Dockerfile.** Host protection against a swarm's fixture-building/probing is a property of the Docker `USER`/bind-mount permission boundary, not of whether the in-container user happens to be root - a non-default `USER` doesn't change what's reachable on the host side of the mount either way. Swarm workers "probably need to install tools sometimes" too, same as the director - covered by the same scoped `sudo` (`apt-get`/`apt`) D66 already added, or a broader grant for a specific test run (below).

**New methodological framing: privilege level is itself an explicit test parameter, not a fixed environment property.** D65/D66's own process directly demonstrated that available access changes the reachable attack surface in ways that are easy to miss (root-in-container + bind-mount = host-level root; non-root + scoped `sudo` = a materially different, much narrower surface). Rather than picking one fixed privilege tier for swarm testing, `SWARM_TESTING.md` should document running the same swarm methodology at different **access bands** and treating divergent findings across bands as signal, not noise. Mechanically, this needs no new infrastructure: `USER` is overridable per-run against the same image (`docker compose run --user root wackypub` for a root-band run, the default `wackypub` user for the normal band, etc.), so varying the band is just a run-time flag, not a second Dockerfile - consistent with D66's "one master container."

**Concrete doc fix**: replace the dead script references with the `docker compose up`/root-`Dockerfile` setup; replace the stale "container runs as root" passage with guidance on choosing (and documenting) which access band a given swarm run is testing, and how to invoke each band (default non-root+scoped-sudo, and an explicit root override for when root-in-container is the thing under test).

**Why**: Keeps D66's "one master container" intact rather than reopening it for a special case, and turns a doc-staleness bug into a genuine methodology improvement this project already has direct, first-hand evidence for - access level materially changes what's findable, so testing across bands finds more than testing at just one.
