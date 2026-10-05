# models/

Trained model artefacts and checkpoints.

## Contents (when populated)

- LSTM disruption predictor checkpoints (`.pt` / `.pth`)
- Any exported ONNX models for deployment

## Notes

- **Do not commit model files** — they are in `.gitignore`
- Models are trained on **synthetic data** from the seeded scenario generator
- CP-SAT solved to optimality on small instances is both the exact baseline and the teacher
  the predictor imitates
- No historical repair logs exist — stated openly
