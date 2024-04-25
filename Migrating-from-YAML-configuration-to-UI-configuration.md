Starting in a future version of the Elasticsearch integration for homeassistant
, the ability to configure settings via YAML will be removed.

Your YAML-based settings will be imported into Homeassistant and future changes must be applied via the UI. Once this happens, changes to the YAML config will have no effect and the existence of a yaml config will cause a warning to be logged in Homeassistant.

Migrating from YAML involves deleting and recreating the integration.
