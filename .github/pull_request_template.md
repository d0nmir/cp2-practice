<!--
Checkpoint 2: your diagnosis. Keep the six headings. After each fix, fill in its block:
  Step:      the name of the Checks step where you saw the fault, as the Actions page shows it
  Log line:  ONE line copied from that step's log in a run where the step FAILED, between the
             backticks, exactly as shown. Not a step name, a file name or a command.
  Changed:   the file you changed, what was wrong and why your fix works, in your own words
English, please. Russian or Kazakh is fine if you are stuck for a word.
-->

### 1. Deployment
- Step: Deployment checks
- Log line: `-> replicas is 1 - run at least 2 copies, so one can fail while another serves`
- Changed: in deployment.yaml i chnged the replicas to 2 because there have to be at least 2 or more copies, so one can fail while another serves

### 2. Services and probes
- Step: Services and probes checks
- Log line: `-> readinessProbe uses tcpSocket - it must be httpGet /healthz (a tcpSocket probe keeps passing while your app is frozen)`
- Changed: in readinessProbe changed the tcpSocket to httpGet because probes have to be real, and added path

### 3. Configuration and secrets
- Step: Configuration and secrets checks
- Log line: `> only PORT comes from a ConfigMap - move at least one more setting there; the container reads Secret 'notes-config' (env API_KEY); only 'app-secret'`
- Changed:

### 4. GitOps
- Step:
- Log line: ``
- Changed:

### 5. Terraform
- Step:
- Log line: ``
- Changed:

### 6. Observability
- Step:
- Log line: ``
- Changed:
