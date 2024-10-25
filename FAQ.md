# Glue Orb FAQ

Typical questions about the Glue orb

---

**Q:**  
  How can I stop duplicate messages in parallel jobs?

**A:**  
  It is not possible to limit the output to a singular notification. The notify command acts as a convenient and parametrizable way to send a `curl` request to the provided Glue WebHook. When a job runs in parallel, each instance runs independently and sends its own notification.

---

**Q:**  
  Is it possible to receive only the final status of the Workflow?

**A:**  
  Each job within a workflow operates independently. Since the orb code executes within each job, it is not able to report on the outcome of the workflow after all jobs have completed. Each job can independently report its individual status.

---

**Q:**  
  How do I use custom environment variables?

**A:**  
  Each step executes as a separate shell. To export environment variables for use in other steps, they must be added to `BASH_ENV`. View [Using Environment Variables](https://circleci.com/docs/2.0/env-vars/#using-parameters-and-bash-environment) and the included usage examples.

---

**Q:**  
  Can other orbs use this Glue Orb?

**A:**  
  If you would like to integrate with this orb from your own orb or service, we recommend having your orb generate a `template.md` file containing the payload of your desired message and saving the destination to an environment variable. Make sure to export the environment variable to `$BASH_ENV`. The user can then select the environment variable created as the template for the Glue orb notification.

---

**Q:**  
  Can I send to multiple targets?

**A:**  
  Yes, the `target` parameter accepts a comma-separated list of thread or group IDs. By default, the orb will attempt to post to `$GLUE_DEFAULT_TARGET`.

  See [How to set Glue target](How-to-set-Glue-target).

---

**Q:**  
  Does it work on Alpine Linux?

**A:**  
  Yes, but both CURL and JQ must be installed on the Docker image prior to running the Glue orb.

---

**Q:**  
  Does it work on Windows?

**A:**  
  Yes. For it to work, you must use `bash.exe` as your [executor's shell](https://circleci.com/docs/using-windows/#specifying-a-shell-with-the-windows-executor).  

---
