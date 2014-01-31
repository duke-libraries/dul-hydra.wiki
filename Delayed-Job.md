# Hooks
* enqueue(job)
* before(job)
* after(job)
* success(job)
* error(job, exception) - "run when a job triggers [an] exception" per [https://groups.google.com/forum/#!topic/delayed_job/cti9mtWe7V0](https://groups.google.com/forum/#!topic/delayed_job/cti9mtWe7V0)
* failure(job) - "run when a job has errored more than the maximum number of retries or if the job fails to deserialize" per [https://groups.google.com/forum/#!topic/delayed_job/cti9mtWe7V0](https://groups.google.com/forum/#!topic/delayed_job/cti9mtWe7V0)