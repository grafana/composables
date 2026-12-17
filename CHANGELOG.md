# Changelog

## [1.2.0](https://github.com/grafana/composables/compare/v1.1.0...v1.2.0) (2026-12-17)


### Features

* **goff:** add accumulation pattern for multi-source flag registration ([7955472](https://github.com/grafana/composables/commit/7955472799caa066790c08efa379b3544bfbd636))
* **goff:** add accumulation pattern for multi-source flag registration ([e05e057](https://github.com/grafana/composables/commit/e05e057f4a437ea9e5dd69e6fe6c3b21248e2ecf))
* **goff:** enable admin API for external flag reload ([9022d59](https://github.com/grafana/composables/commit/9022d5985b284fc009f520379942d599722a861d))
* **goff:** enable admin API for external flag reload ([79b2799](https://github.com/grafana/composables/commit/79b2799cfa1f3a24acb1329f0ccdfaf17bdc978e))
* **grafana:** accumulate ini settings and merge list env vars ([e1c1ba4](https://github.com/grafana/composables/commit/e1c1ba4dd4c27c035d28851ab72cb3b5de876ae3))
* **grafana:** add register_ini and register_ini_file ([bfe8114](https://github.com/grafana/composables/commit/bfe8114e621997cb5b85aeed51a9ef531435c2f8))
* **grafana:** add v3 flag to register_plugin ([e135314](https://github.com/grafana/composables/commit/e1353144319c63850e7b8884ff35150ba2c7f19b))
* **grafana:** declare x-cc-exec for compose_composer startup steps ([a116ad8](https://github.com/grafana/composables/commit/a116ad84599c3905555321b19663f6ca175a9467))
* **grafana:** declare x-cc-exec for compose_composer startup steps ([f6e3a4a](https://github.com/grafana/composables/commit/f6e3a4aaf3058b35046444ffea5df79b35cacf9a))
* **k3s-apiserver:** let consumers turn off the kube aggregator ([d8c5f88](https://github.com/grafana/composables/commit/d8c5f888af76f1d4fc339f428c773f35aedfe3f4))
* **k3s-apiserver:** let consumers turn off the kube aggregator ([e265066](https://github.com/grafana/composables/commit/e26506620392fa53dadd67e98d6f0d94cc3a6a7a))


### Bug Fixes

* **azurite:** use 127.0.0.1 in health check ([8cd2683](https://github.com/grafana/composables/commit/8cd2683ae2bddaba1ba3fc00e6e2dc5c3aabddd1))
* fail make test when tilt ci fails ([b65da8b](https://github.com/grafana/composables/commit/b65da8ba83e48f8f4a2e0af81e9d0fd87c877e10))
* fail make test when tilt ci fails ([aa3e164](https://github.com/grafana/composables/commit/aa3e1641827622bd51971393c5413cccc9989c1e))
* **goff:** address PR review feedback on accumulation pattern ([de5689a](https://github.com/grafana/composables/commit/de5689a4d37b61c9babc1928224bf03cdbdba54b))
* **goff:** remove Docker configs and healthcheck from distroless image ([4d68c7f](https://github.com/grafana/composables/commit/4d68c7f234ba8b9d540f5d8c403a5dffe8e30b09))
* **goff:** start with an empty flags file when no flags are registered ([4c0d4cc](https://github.com/grafana/composables/commit/4c0d4cc89d64e7486dda5300d483bf70834cb65c))
* **grafana:** fail make test when tilt ci fails ([451c27c](https://github.com/grafana/composables/commit/451c27c54e98468c097f90f78fdc3b8521066b1b))
* **grafana:** merge list settings in register_environment ([c5900c7](https://github.com/grafana/composables/commit/c5900c794ac743660c526e55f21e79dc9b6b1f4b))
* **jaeger:** stop mapping two container ports to the same host port ([a15a686](https://github.com/grafana/composables/commit/a15a68661b1620a36aac128537cc01f8a94db68d))
* **k3s-apiserver:** do not wait for one-shot services in the integration test ([4857439](https://github.com/grafana/composables/commit/48574390ff5cf733bc4d77879571ec9b9d1aa155))
* **k3s-apiserver:** enable kube aggregator through config key ([f378284](https://github.com/grafana/composables/commit/f3782841ec6731b609873f39943848c7a03336e0))
* **k3s-apiserver:** enable kube aggregator through config key ([9d0ea92](https://github.com/grafana/composables/commit/9d0ea925ac7fbe0d9e3b508bdc100af8d967b2ee))

## [1.1.0](https://github.com/grafana/composables/compare/v1.0.7...v1.1.0) (2026-04-14)


### Features

* add release-please ([a689103](https://github.com/grafana/composables/commit/a68910353f8be636fd358a697103900fcb72585a))
* add release-please for per-composable versioning ([5413b0f](https://github.com/grafana/composables/commit/5413b0fb8cfe03eda0ebaf8d0869ad490301cfef))


### Bug Fixes

* **goff,falkordb,redisearch:** port conflict, missing .gitignore, image pin ([7ab859e](https://github.com/grafana/composables/commit/7ab859e685dfab3caf6f25620b0e5c9ef8103de9))
* **goff:** replace volume mount with configs injection in register_flags() ([76fce5c](https://github.com/grafana/composables/commit/76fce5c3c42e134b4a2f3915fbfadf129b89a894))
* simplify release-please to single root package ([642d76c](https://github.com/grafana/composables/commit/642d76cb62bbdab0102dbee2e4467cbd7f428e95))

## 0.1.0 (Unreleased)

Initial release.
