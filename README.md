# End-to-end MLOps pipeline

CSS426 Lab 2, experiment 7. The GitHub Actions workflow runs the unit test, trains and evaluates an Iris classifier, validates the saved model, runs a sample prediction, and uploads the model and metrics.

## Run locally

```sh
python -m pip install -r requirements.txt
python -m pytest tests/test_app.py -v
python src/train.py
python -m pytest tests/test_model.py -v
python src/predict.py
```
