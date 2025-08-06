# Automated-Resume-Parser
A system to extract and categorize information from resumes
# Automated-Resume-Parser
A system to extract and categorize information from resumes

# 1. Setup Database (PostgreSQL)
CREATE TABLE candidates (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    phone VARCHAR(20),
    skills TEXT[],
    education JSONB,
    experience JSONB,
    raw_text TEXT,
    file_path VARCHAR(255),
    uploaded_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

# 2. Python Resume Parser (parser.py)
import pdfplumber
import spacy
from datetime import datetime
import re

nlp = spacy.load("en_core_web_sm")

def extract_text_from_pdf(pdf_path):
    with pdfplumber.open(pdf_path) as pdf:
        text = "\n".join([page.extract_text() for page in pdf.pages])
    return text

def parse_resume(text):
    doc = nlp(text)
    
    # Extract name (first entity labeled as PERSON)
    name = None
    for ent in doc.ents:
        if ent.label_ == "PERSON":
            name = ent.text
            break
    
    # Extract email
    email = re.search(r'[\w\.-]+@[\w\.-]+', text)
    email = email.group(0) if email else None
    
    # Extract phone
    phone = re.search(r'(\+?\d{1,3}[-\.\s]?)?\(?\d{3}\)?[-\.\s]?\d{3}[-\.\s]?\d{4}', text)
    phone = phone.group(0) if phone else None
    
    # Extract skills (simple version)
    skills = []
    skill_keywords = ["python", "java", "sql", "flask", "django", "machine learning"]
    for token in doc:
        if token.text.lower() in skill_keywords:
            skills.append(token.text.lower())
    
    # Extract education (simplified)
    education = []
    edu_keywords = ["university", "college", "institute", "school", "bachelor", "master", "phd"]
    for sent in doc.sents:
        if any(keyword in sent.text.lower() for keyword in edu_keywords):
            education.append(sent.text)
    
    return {
        "name": name,
        "email": email,
        "phone": phone,
        "skills": list(set(skills)),
        "education": education,
        "raw_text": text
    }

# 3. Flask API (app.py)
from flask import Flask, request, jsonify
from parser import extract_text_from_pdf, parse_resume
import os
import psycopg2
from werkzeug.utils import secure_filename

app = Flask(__name__)

# Database configuration
DB_CONFIG = {
    "dbname": "resume_parser",
    "user": "postgres",
    "password": "password",
    "host": "localhost"
}

UPLOAD_FOLDER = 'uploads'
os.makedirs(UPLOAD_FOLDER, exist_ok=True)
app.config['UPLOAD_FOLDER'] = UPLOAD_FOLDER

def save_to_db(data, filename):
    conn = psycopg2.connect(**DB_CONFIG)
    cur = conn.cursor()
    
    query = """
    INSERT INTO candidates (name, email, phone, skills, education, raw_text, file_path)
    VALUES (%s, %s, %s, %s, %s, %s, %s)
    """
    
    cur.execute(query, (
        data.get('name'),
        data.get('email'),
        data.get('phone'),
        data.get('skills'),
        data.get('education'),
        data.get('raw_text'),
        filename
    ))
    
    conn.commit()
    cur.close()
    conn.close()

@app.route('/upload', methods=['POST'])
def upload_resume():
    if 'file' not in request.files:
        return jsonify({"error": "No file uploaded"}), 400
    
    file = request.files['file']
    if file.filename == '':
        return jsonify({"error": "No selected file"}), 400
    
    if file:
        filename = secure_filename(file.filename)
        filepath = os.path.join(app.config['UPLOAD_FOLDER'], filename)
        file.save(filepath)
        
        try:
            text = extract_text_from_pdf(filepath)
            parsed_data = parse_resume(text)
            save_to_db(parsed_data, filename)
            return jsonify(parsed_data)
        except Exception as e:
            return jsonify({"error": str(e)}), 500

@app.route('/search', methods=['GET'])
def search_candidates():
    skill = request.args.get('skill')
    education = request.args.get('education')
    
    conn = psycopg2.connect(**DB_CONFIG)
    cur = conn.cursor()
    
    query = "SELECT id, name, email, skills, education FROM candidates WHERE 1=1"
    params = []
    
    if skill:
        query += " AND %s = ANY(skills)"
        params.append(skill.lower())
    
    if education:
        query += " AND education::text ILIKE %s"
        params.append(f"%{education}%")
    
    cur.execute(query, params)
    results = cur.fetchall()
    
    candidates = []
    for row in results:
        candidates.append({
            "id": row[0],
            "name": row[1],
            "email": row[2],
            "skills": row[3],
            "education": row[4]
        })
    
    cur.close()
    conn.close()
    
    return jsonify(candidates)

if __name__ == '__main__':
    app.run(debug=True)

# 4. Frontend (HTML/CSS/JS)
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Resume Parser</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 20px;
            background-color: #f5f5f5;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        .upload-section {
            border: 2px dashed #ccc;
            padding: 40px;
            text-align: center;
            margin-bottom: 30px;
            border-radius: 5px;
        }
        .search-section {
            margin-bottom: 30px;
        }
        .results-section table {
            width: 100%;
            border-collapse: collapse;
        }
        .results-section th, .results-section td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: left;
        }
        .results-section tr:nth-child(even) {
            background-color: #f2f2f2;
        }
        button {
            background-color: #4CAF50;
            color: white;
            padding: 10px 15px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        button:hover {
            background-color: #45a049;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Resume Parser System</h1>
        
        <div class="upload-section">
            <h2>Upload Resume</h2>
            <input type="file" id="resumeUpload" accept=".pdf,.doc,.docx">
            <button onclick="uploadResume()">Upload</button>
            <div id="uploadStatus"></div>
        </div>
        
        <div class="search-section">
            <h2>Search Candidates</h2>
            <div>
                <label for="skillSearch">Skill:</label>
                <input type="text" id="skillSearch" placeholder="e.g., Python">
                
                <label for="eduSearch">Education:</label>
                <input type="text" id="eduSearch" placeholder="e.g., Computer Science">
                
                <button onclick="searchCandidates()">Search</button>
            </div>
        </div>
        
        <div class="results-section">
            <h2>Search Results</h2>
            <table id="resultsTable">
                <thead>
                    <tr>
                        <th>Name</th>
                        <th>Email</th>
                        <th>Skills</th>
                        <th>Education</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
        </div>
    </div>

    <script>
        async function uploadResume() {
            const fileInput = document.getElementById('resumeUpload');
            const statusDiv = document.getElementById('uploadStatus');
            
            if (fileInput.files.length === 0) {
                statusDiv.textContent = "Please select a file first";
                return;
            }
            
            const formData = new FormData();
            formData.append('file', fileInput.files[0]);
            
            try {
                const response = await fetch('/upload', {
                    method: 'POST',
                    body: formData
                });
                
                const data = await response.json();
                if (response.ok) {
                    statusDiv.textContent = `Successfully parsed: ${data.name || 'Unknown'}`;
                } else {
                    statusDiv.textContent = `Error: ${data.error}`;
                }
            } catch (error) {
                statusDiv.textContent = `Error: ${error.message}`;
            }
        }
        
        async function searchCandidates() {
            const skill = document.getElementById('skillSearch').value;
            const education = document.getElementById('eduSearch').value;
            
            let url = '/search?';
            if (skill) url += `skill=${encodeURIComponent(skill)}&`;
            if (education) url += `education=${encodeURIComponent(education)}`;
            
            try {
                const response = await fetch(url);
                const candidates = await response.json();
                
                const tableBody = document.querySelector('#resultsTable tbody');
                tableBody.innerHTML = '';
                
                candidates.forEach(candidate => {
                    const row = document.createElement('tr');
                    
                    const nameCell = document.createElement('td');
                    nameCell.textContent = candidate.name || 'N/A';
                    row.appendChild(nameCell);
                    
                    const emailCell = document.createElement('td');
                    emailCell.textContent = candidate.email || 'N/A';
                    row.appendChild(emailCell);
                    
                    const skillsCell = document.createElement('td');
                    skillsCell.textContent = candidate.skills?.join(', ') || 'N/A';
                    row.appendChild(skillsCell);
                    
                    const eduCell = document.createElement('td');
                    eduCell.textContent = candidate.education?.join('; ') || 'N/A';
                    row.appendChild(eduCell);
                    
                    tableBody.appendChild(row);
                });
            } catch (error) {
                console.error('Search error:', error);
            }
        }
    </script>
</body>
</html>

