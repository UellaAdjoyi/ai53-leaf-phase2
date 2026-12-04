# AI53 Phase 2 lab report

At each milestone, copy the observed results under **Checkpoint**, then answer the matching **Question** from the Lab Guide.

## Milestone 1 · Inspect the model handoff

### Checkpoint 1 · Evidence

- GitHub repository URL: `https://github.com/UellaAdjoyi/ai53-leaf-phase2 `
- Expected model version: `phase1-reference-v1`
- Three class labels: `angular_leaf_spot`, `bean_rust`, `healthy`
- First pushed commit SHA: `b2e135cd02b8025f548230e9a6496f51b272c911`

### Question 1 · Explanation

Answer: The model version identifies the specific version of the trained model that is being used for predictions. it allows us to know which model was deployed and helps with traceability.

The Git SHA identifies a specific commit in the repository. It represents the exact snapshot of the project files in a unique way at the time of the commit.

## Milestone 2 · Serve predictions with FastAPI

### Checkpoint 2 · Evidence

- Final API test count after TODO 1: {
  "label": "angular_leaf_spot",
  "confidence": 0.5016346573829651,
  "model_version": "phase1-reference-v1"
}
- Browser prediction JSON for `data/current/leaf-01.jpg` (`UNAVAILABLE` and the error shown if the page gives no prediction):

### Question 2 · Explanation

Answer:
The /health checks whether the application is running and able to respond to requests. It does not verify that all required resources are available.

The /read performs additional checks to ensure the service is actually ready to serve predictions, including confirming that the machine learning model has been loaded successfully and is available for inference.

The model version is included in the prediction response to provide traceability.

## Milestone 3 · Run tests and build in GitHub Actions

### Checkpoint 3 · Evidence

- Local branch: `main`
- Local commit SHA: `a6f795cc0718245619cb9ac8d57e2680670911ad`
- Local API test count:
- Actions run source (`main`, `PULL REQUEST` or `UNAVAILABLE`):
- Actions run URL: https://github.com/UellaAdjoyi/ai53-leaf-phase2/actions/runs/47348154735
- `tests` job status: Succeed
- `docker-build` job status: PASS
- Container smoke result or first failed CI step: PASS

For the two job statuses, use `PASS`, `FAIL`, `PENDING`, `SKIPPED`, `CANCELLED` or `UNAVAILABLE`. Use `SKIPPED` when Actions shows that a job was skipped. Use `UNAVAILABLE` for missing CI evidence.

### Question 3 · Explanation

Answer:
The needs: tests setting ensures that the docker-build job runs only after the tests job succeeds. This acts as a quality gate and prevents building a container from failing code.

We check the run on main after merging the pull request because main is the production source of truth. Confirming a successful run on main verifies that the final merged code passes all CI checks and is ready for deployment.

## Milestone 4 · Verify a staging release

### Checkpoint 4 · Evidence

- Mode (`RENDER` or `LOCAL`):LOCAL
- Target URL: https://ai53-leaf-phase2.onrender.com
- Tested commit SHA: `a6f795cc0718245619cb9ac8d57e2680670911ad`
- Expected model version from Checkpoint 1: `phase1-reference-v1`
- Observed model version from `/ready` (`UNAVAILABLE` if it returned none): `phase1-reference-v1`
- Smoke check result (`PASS` or `FAIL`): `PASS`
- First error, if any:
- Earlier Render attempt, if switching to local (URL if available and reason for switching):

### Question 4 · Explanation

Answer:

No, I would not approve the deployment. A 200 OK response from /health only indicates that the application is running and responding to requests. If /predict returns an unexpected model version, it suggests that the wrong model may have been loaded or deployed.

The first thing I would check is which model artifact was deployed and whether the configured model version matches the expected version. I would then review the deployment configuration, environment variables, startup logs, and build artifacts to verify that the correct model was packaged and loaded by the application.

## Milestone 5 · Compare input distributions

### Checkpoint 5 · Evidence

Fill each row from its own `summary.json`. Use the file from the CURRENT report for the first row and the file from the SHIFTED report for the second. In both files, `current_mean` is the mean brightness of the batch you checked. Use the exact `score` (p-value) and `threshold` (cutoff). Enter `DRIFT` when `drift_detected` is true and `NO DRIFT` when it is false.

| Batch | Reference mean (`reference_mean`) | Batch mean (`current_mean`) | Method | Score | Threshold | Result (`DRIFT` or `NO DRIFT`) |
| --- | --- | --- | --- | --- | --- | --- |
| `CURRENT` |0.4724440528104574 |0.47574189751633994 |K-S p_value |0.8079631540901643 |0.05 | NO DRIFT|
| `SHIFTED` |0.4724440528104574 |0.16466240836601304 |K-S p_value |1.6911233892144742e-17 | 0.05 |DRIFT |

- Final full test count: 30

### Question 5 · Explanation

Answer:
For the CURRENT batch, the p-value is 0.8079631540901643, which is much higher than the threshold of 0.05. Since the p-value is greater than the threshold, there is not enough evidence to conclude that the current data distribution differs from the reference distribution. Therefore, the result is NO DRIFT.

For the SHIFTED batch, the p-value is 1.6911233892144742 × 10^-17, which is far below the threshold of 0.05. Since the p-value is smaller than the threshold, the current data distribution is significantly different from the reference distribution, so the result is DRIFT.

A real-world change that could cause the brightness shift is a change in image capture conditions, such as different lighting, shadows, camera settings, exposure levels, weather conditions, or a new camera being used to collect images.

Labels are needed to check accuracy because accuracy measures whether the model's predictions match the true classes. Drift detection only indicates that the input data distribution has changed; without the correct labels (ground truth), we cannot determine whether the model's predictions are still correct or whether performance has degraded.
