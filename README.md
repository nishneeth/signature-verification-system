# Signature Verification System
A full-stack signature verification application for banks and other organizations. The system lets managers register account holders, stores reference signatures in MongoDB, and compares uploaded signatures against those references using a TensorFlow Siamese model.
## Features
- Manager signup and login
- Account-holder registration with a reference signature
- JWT-based customer and manager authentication
- Signature upload and verification
- Genuine/forged prediction with a similarity score
- Verification history stored per account
- Customer profile with previous uploads and results
- EJS-based responsive web interface
## How It Works
1. A manager logs in and registers an account holder with a reference signature.
2. The account holder logs in with the account number.
3. The account holder uploads a signature to verify.
4. Express stores the uploaded signature and sends both signature images to the Flask API as Base64 data.
5. The Flask API resizes and normalizes the images, then passes them to the Siamese TensorFlow model.
6. The API returns `Genuine` or `Forged` based on the configured similarity threshold.
7. Express stores the verification result and timestamp in MongoDB.
## Technology Stack
| Component | Technology |
| --- | --- |
| Web application | Node.js, Express.js |
| Frontend | EJS, HTML, CSS, JavaScript |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Tokens, HTTP-only cookies |
| File handling | Multer |
| Verification API | Python, Flask |
| Machine learning | TensorFlow/Keras, NumPy, Pillow |
## Project Structure
```text
.
├── app.py                        # Flask verification API
├── index.js                      # Express web application
├── package.json                  # Node.js dependencies and scripts
├── siamese_model_for_flask.keras # TensorFlow model (Git LFS)
├── public/                       # Static images and assets
├── sampledata/                   # Genuine and forged signature samples
└── views/                        # EJS templates
```
## Prerequisites
- Node.js 18 or newer
- npm
- Python 3.9 or newer
- MongoDB running locally or a MongoDB connection string
- Git LFS
- A TensorFlow-compatible environment
The repository model is stored with Git LFS and is approximately 574 MB.
## Installation
### 1. Clone the repository
```bash
git clone https://github.com/nishneeth/signature-verification-system.git
cd signature-verification-system
git lfs pull
```
### 2. Install Node.js dependencies
```bash
npm install
```
### 3. Install Python dependencies
```bash
python -m venv .venv
source .venv/bin/activate
pip install flask tensorflow numpy pillow
```
On Windows, activate the virtual environment with:
```powershell
.venv\Scripts\Activate.ps1
```
### 4. Start MongoDB
The Express application currently expects MongoDB at:
```text
mongodb://localhost:27017/login
```
Start MongoDB locally or change the connection string in `index.js`.
### 5. Configure the model path
`app.py` contains a Windows-specific model path. Update `MODEL_PATH` to point to the downloaded Keras model:
```python
MODEL_PATH = "siamese_model_for_flask.keras"
```
If the model file is not present after cloning, run:
```bash
git lfs pull
```
## Running the Application
Start the Flask verification API:
```bash
python app.py
```
Flask will listen on `http://localhost:5000`.
In a second terminal, start the Express application:
```bash
npm start
```
The web interface will be available at `http://localhost:8000/api/home`.
## Application Routes
| Route | Purpose |
| --- | --- |
| `/api/home` | Public landing page |
| `/api/manager-login` | Manager login |
| `/api/manager-signup` | Manager registration |
| `/api/signup` | Register an account holder and reference signature |
| `/api/login` | Account-holder login |
| `/api/dashboard` | Upload signatures for verification |
| `/api/profile` | View uploaded signatures and verification history |
## Verification API
**Endpoint:** `POST http://localhost:5000/api/verify_signature`
Request body:
```json
{
  "uploaded_image": "<Base64-encoded uploaded signature>",
  "real_image": "<Base64-encoded reference signature>"
}
```
Response:
```json
{
  "prediction": "Genuine",
  "score": 0.82
}
```
The Flask service currently classifies a result as `Genuine` when its similarity score is greater than `0.6`; otherwise, it classifies it as `Forged`.
## Sample Data
The `sampledata` directory contains signature samples organized by person. Each directory includes `original_*` and `forgeries_*` image sets that can be used for testing genuine and forged comparisons.
## Notes
- MongoDB must be running before starting the Express server.
- The Flask model must be downloaded through Git LFS and the path in `app.py` must be valid.
- Passwords and JWT secrets are currently stored directly in the application source. They should be moved to environment variables before deployment.
- For production use, replace the local MongoDB connection and hard-coded secrets, enable HTTPS, and review authentication, upload validation, and model threshold tuning.
