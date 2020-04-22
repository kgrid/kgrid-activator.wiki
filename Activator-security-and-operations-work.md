### Overall goals

##### Reduce API surface

##### Secure Admin, Shelf, Import/Export, Request APIS 

##### Sandbox runtimes (KOs)

##### Limit Access to KO artifacts (but expose metadata and service)

##### [Improve observability](https://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-features.html)

##### Provide deployment examples (incl. container)

##### Clarify and enforce `dev` mode vs. `prod` mode


#

### Selected stories

* Establish `dev` and `prod` profiles with associated policy properties; default=prod

* Turn off import/export API by policy (prod)

* Reduce exposure of object artifacts via `shelf` API (prod); still need _proxy adapter_ and embedded runtime access, 

* Clean up `/kos` API, e.g. always allow metadata and service access via API (should not need deployment and artifact access)

* Add _resource adapter_ for controlled access to KO public resources

* Secure `proxy adapter` runtime API to provide access to artifacts in the deployment descriptor only

* Secure actuator endpoints, spring.securtity.user.*  properties, secure by default, allow token for machine access, something like `*.roles=admin`

* Use only `/info`, `/health` actuator endpoints; add health indicators, @Endpoint for custom if needed; auto-secured behind `/actuator`

* Move activator specific info, status, health endpoints to Spring actuator framework

* secure embedded runtimes against read/write for file and network access. Some of this is deployment config, some is embedded engine config and lifecycle

* Provide examples of secure deployments incl. container (Docker, OCI)

* Add request/correlation id for tracing request -> execute -> response -> client

* Add signature verification on activation (by policy). Have to add signature generation to KGrid CLI

* Add self-test (by policy) on activation 



