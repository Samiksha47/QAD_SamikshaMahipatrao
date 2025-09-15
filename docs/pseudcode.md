stage: build_and_test
   run: compile()
   run: unit_tests()
   if tests.failed:
       fail_pipeline("Unit tests failed")
       notify_developers("Build or unit tests failed")
       exit_pipeline()

stage: sast_scan
   findings = run_sast()
   if findings.critical > 0:
       block_merge()
       notify_developers("Critical issues found in SAST")
       create_ticket(findings)
       exit_pipeline()

stage: dependency_scan
   findings = run_sca()
   if findings.critical > 0:
       block_merge()
       notify_developers("Critical vulnerabilities found in dependencies")
       create_ticket(findings)
       exit_pipeline()

stage: secret_scan
   secrets = run_secret_scan()
   if secrets.found:
       block_merge()
       notify_developers("Secrets detected in the codebase")
       create_ticket(secrets)
       exit_pipeline()

stage: container_image_build_and_scan
   build_image()
   findings = scan_container_image()
   if findings.critical > 0:
       block_merge()
       notify_developers("Critical vulnerabilities found in container image")
       create_ticket(findings)
       exit_pipeline()

stage: dast_scan
   findings = run_dast()
   if findings.critical > 0:
       block_merge()
       notify_developers("Critical issues found in DAST")
       create_ticket(findings)
       exit_pipeline()

stage: compliance_checks
   compliance_status = run_compliance_checks()
   if compliance_status.failed:
       block_merge()
       notify_developers("Compliance checks failed")
       create_ticket(compliance_status)
       exit_pipeline()

stage: deployment
   deploy_to_environment()
   notify_developers("Deployment successful")

stage: runtime_monitoring
   findings = monitor_runtime()
   if findings.critical > 0:
       notify_developers("Critical runtime issues detected")
       create_ticket(findings)
   else:
       notify_developers("Runtime monitoring passed")