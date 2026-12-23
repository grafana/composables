.PHONY: test
test: integration-test integration-test-grafana-router
	@(cd test; tilt ci)

.PHONY: integration
integration-test:
		@(cd test; rc=0; tilt -f Tiltfile.integration ci || rc=$$?; tilt -f Tiltfile.integration down; exit $$rc)

.PHONY: integration-test-grafana-router
integration-test-grafana-router:
		@(cd test; tilt -f Tiltfile.integration-grafana-router down --delete-volumes 2>/dev/null || true; rc=0; tilt -f Tiltfile.integration-grafana-router ci || rc=$$?; tilt -f Tiltfile.integration-grafana-router down --delete-volumes; exit $$rc)
