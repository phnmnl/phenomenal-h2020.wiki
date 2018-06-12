* **Q:** Galaxy spins up correctly on Kubernetes but I get this error on the Galaxy logs every time I try to send a job from Galaxy:

```
requests.packages.urllib3.connectionpool DEBUG 2018-06-12 11:01:49,163 "GET /apis/batch/v1/namespaces/default/jobs/galaxy-1 HTTP/1.1" 403 309
galaxy.jobs.runners ERROR 2018-06-12 11:01:49,164 (1) Unhandled exception calling queue_job
Traceback (most recent call last):
  File "/galaxy/lib/galaxy/jobs/runners/__init__.py", line 104, in run_next
    method(arg)
  File "/galaxy/lib/galaxy/jobs/runners/kubernetes.py", line 117, in queue_job
    if job.exists() and not self._galaxy_instance_id:
  File "/galaxy/.venv/local/lib/python2.7/site-packages/pykube/objects.py", line 87, in exists
    self.api.raise_for_status(r)
  File "/galaxy/.venv/local/lib/python2.7/site-packages/pykube/http.py", line 106, in raise_for_status
    raise HTTPError(resp.status_code, payload["message"])
HTTPError: jobs.batch "galaxy-1" is forbidden: User "system:serviceaccount:default:default" cannot get jobs.batch in the namespace "default"
```

  * **A:** This probably a misconfiguration of the RBAC settings. Make sure that you called the helm repo (galaxy or galaxy-stable) with rbac_needed=true variable.