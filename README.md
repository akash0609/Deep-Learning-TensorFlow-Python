# Deep Learning with TensorFlow: Earnings Prediction

A feed-forward neural network (9 inputs, hidden layers of 50, 100 and 50 ReLU units, 1 output) that predicts `total_earnings`, built up step by step from definition to cloud serving.

## Scripts, in learning order
| Script | Adds |
|---|---|
| `model final.py` | Network, cost function and optimiser definition (no training) |
| `training_loop final.py` | Training loop |
| `model_logging final.py` | TensorBoard logging and a sample prediction |
| `visualize_training final.py` | Named runs, with a 20-node first layer for comparison |
| `custom_visualization final.py` | Histogram of predicted values |
| `export_model_for_cloud final.py` | Exports a SavedModel to `exported_model/` |
| `call_cloud_service final.py` | Requests a prediction from a model hosted on Google Cloud ML Engine |

## Data (not included)
`sales_data_training.csv` and `sales_data_test.csv`: nine numeric feature columns plus `total_earnings`.

## Setup
Uses the **TensorFlow 1.x** API (`tf.placeholder`, `tf.contrib`), which needs Python 3.7 or older.
```bash
pip install "tensorflow<2" pandas scikit-learn google-api-python-client oauth2client
```

## Usage
```bash
python "training_loop final.py"
python "model_logging final.py"
tensorboard --logdir=logs
python "export_model_for_cloud final.py"
```
The export fails if `exported_model/` already exists. For the cloud script, set your project ID and model name and supply `credentials.json` (never commit it). Google's legacy ML Engine service may no longer be available.
