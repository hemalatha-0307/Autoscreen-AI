# 📄 AutoScreen AI

**Turning hours of manual resume screening into a fully automatic AWS pipeline: one upload, 10 fields extracted, zero manual steps.**

![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white) ![Lambda](https://img.shields.io/badge/Lambda-FF9900?logo=awslambda&logoColor=white) ![S3](https://img.shields.io/badge/S3-569A31?logo=amazons3&logoColor=white) ![Textract](https://img.shields.io/badge/Textract-01A88D?logo=amazonwebservices&logoColor=white) ![Comprehend](https://img.shields.io/badge/Comprehend-01A88D?logo=amazonwebservices&logoColor=white) ![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?logo=amazondynamodb&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

🎥 **[Watch the demo](https://www.linkedin.com/feed/update/urn:li:activity:7359301981309427712/)**

---

This system utilizes:
- 🗂️ **Amazon Textract** for extracting text from PDF resumes.
- 🧠 **Amazon Comprehend** for NLP-based field/entity detection.  
- 🗃️ **DynamoDB** to store structured data.  
- 📤 **CSV output** for recruiters to download and review. 

---

## 💼 What AutoScreen AI Can Do

✔️ Auto-extracts fields like:
- Name  
- Email & Phone  
- Education  
- Work Experience  
- Projects  
- Certifications  
- Languages Known  
- Achievements

✔️ No manual parsing needed  
✔️ Structured resume insights in tabular format  
✔️ Ready for HR analytics or filtering  
✔️ Output stored in **DynamoDB** and downloadable as `.csv`

---

## 🧪 Sample Resumes Used

Here are the resumes that were analyzed using AutoScreen AI:

| Resume Name         | Image Preview                                |
|---------------------|----------------------------------------------|
| Sasha Wagner Resume | ![Sasha](Sasha%20Wagner.png)   | 
| Hal Feeney Resume   | ![Hal](Hal%20Feeney.png)       |

---

## 📊 Output Screenshot

A quick look at the output structured data from DynamoDB:

![DynamoDB Output Screenshot](DynamoDB%20table.png)

---

## ⚙️ How It Works - Project Flow

1. Resume (PDF) uploaded to **S3 Bucket**.
2. **Lambda function** is triggered.
3. **Textract** reads the text from the resume.
4. **Comprehend** analyzes and extracts entities like Name, Email, Skills, etc.
5. Final structured data is saved in **DynamoDB**.
6. Data is exported as CSV for viewing or processing.

---

## 🏗️ Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'lineColor':'#9AA5B1','fontFamily':'Inter, sans-serif','clusterBkg':'#FAFBFC','clusterBorder':'#D8DEE4'},'flowchart':{'nodeSpacing':22,'rankSpacing':30,'curve':'basis'}}}%%
flowchart TB
    subgraph IN["📥 Trigger"]
      direction LR
      R([📄 Resume PDF]):::user --> S3[(S3 bucket)]:::store -- upload event --> L[AWS Lambda<br/>Python]:::compute
    end
    subgraph AI["🧠 Extract & store"]
      direction LR
      T[Textract<br/>text extraction]:::ai --> C[Comprehend<br/>entities + rule-based parsing]:::ai --> D[(DynamoDB<br/>ResumeDetails)]:::store --> CSV([📊 CSV for recruiters]):::out
    end
    IN --> AI

    classDef user fill:#FDE2E4,stroke:#F4A6AE,color:#333
    classDef store fill:#E2ECFD,stroke:#A7C4F2,color:#333
    classDef compute fill:#FFF4DC,stroke:#F2D28B,color:#333
    classDef ai fill:#EFE7FB,stroke:#C6B1EE,color:#333
    classDef out fill:#E3F6EC,stroke:#7CC79F,color:#333
```

---

## 💡 Key Features
- 🚀 End to End Automation - No manual intervention needed; resumes are auto-processed from upload to output.
- 🧠 NLP + Rules Extraction - Amazon Comprehend detects names and entities; rule-based parsing pulls email, phone, education and resume sections.
- 📦 Structured Data Storage - Cleanly stores extracted data in DynamoDB for fast access and scalability.
- 📊 Recruiter-Ready Output - Generates CSV files that can be directly used for filtering or analysis.
- ⚡ Serverless by Design - Every upload to S3 triggers its own Lambda run, so it scales with volume and there are no servers to manage.

---

## 📌 Technologies Used

- AWS S3
- AWS Lambda (Python 3.9)
- Amazon Textract
- Amazon Comprehend
- Amazon DynamoDB

---

## 📁 Files in This Repository

| File Name                  | Description                                      |
|----------------------------|--------------------------------------------------|
| `README.md`                | This file with full project documentation.       |
| `Sasha wagner results.csv` | Output CSV from Sasha Wagner's resume.           |
| `Hal feeney results.csv`   | Output CSV from Hal Feeney's resume.             |
| `lambda_function.py`       | Lambda function handling Textract + Comprehend.  |
| `Sasha Wagner.png`         | Sasha Wagner Resume.  |
| `Hal Feeney.png`           | Hal Feeney Resume .  |
| `DynamoDB table.png`       | Output DynamoDB table in AWS.  |

---

## 🧭 Design Decisions

**Why it's built this way**
- **Event-driven:** the S3 upload *is* the trigger, so there's no queue to babysit and no server to keep running.
- **Managed AI services first:** Textract and Comprehend handle OCR and entity detection, and simple rules cover fields with a fixed format (email, phone, section headers).

**If I rebuilt it today**
- 🤖 **LLM-based extraction with Amazon Bedrock,** replacing the fixed skills keyword list so it works for any role.
- 🎯 **A confidence score per field,** so recruiters know exactly what to double-check.
- 🛟 **A dead-letter queue for failed runs,** so a broken PDF is never silently lost.

---

## 🔗 Project Demo
👉 Watch the demo video on LinkedIn: [AutoScreen AI Demo](https://www.linkedin.com/feed/update/urn:li:activity:7359301981309427712/)

---

## 👩‍💻 Author
**Hemalatha M**  
*I build AI that people rely on, and the systems that keep it honest.*

[GitHub](https://github.com/hemalatha-0307) · [LinkedIn](https://www.linkedin.com/in/hemalatha-m07)
