# 📌 Project Proposal (Draft)

## 📝 Project Title  
**Electronic Medical Records**

---

## 🔍 Problem Statement  
As the modern world continues to change and revolve, accidents and the need for a stronger hospital foundation becomes a need. Things can easily go haywire when data piles up and remains messy--eventually leading to the collapse of previous comprehended information and the slow moving of things that are expected to be progressive around the hospital. We need to give patients the right service through an enhanced, more organized, active, and accessible medical records that can be updated every checkup, hence the creation of a Health Record that revolves around the digital world. 

---

## 🎯 Project Objectives  
- Objective 1: To organize and manage patient records which enhances the ability to comprehend and apply the JSON datset.
- Objective 2: To analyze patient data and identify common medical conditions, allowing the recognition of patterns and trends in the data.
- Objective 3: To track patient’s medical visits, diagnoses, and treatments that tests the real-world application of Python coding and concepts through a simple JSON file. 

---

## ⚙️ Planned Features  

- Feature 1: **Patient Search** - Search for patients using their ID or name. 
- Feature 2: **Medical History** - View a patient’s previous diagnoses and treatments. 
- Feature 3: **Visit Tracker** - Count and display each patient’s medical visits.  
- Feature 4: **Diagnosis Statistics** - Count the most common diagnoses.
- Feature 5: **Average Visits** - Calculate the average number of medical visits per patient


---

## ⌨️ Planned Inputs and Outputs  

- **Inputs**  
  The user needs to provide the following information for each patient:
- patient_id
- name
- age
- gender
- visits

Each medical visit must contain:
- visit_date
- diagnosis
- treatment
- doctor
- notes

- **Outputs**
- The values

  
- patient_id: [value]
- name: [value]
- age: [value]
- gender: [value]
- visits: [value]

  - visit_date: [value]
    - diagnosis: [value]
    - treatment: [value]
    - doctor: [value]
    - notes: [value]

---

## 🧠 Logic Plan  

The program will begin by loading the patient information stored in a JSON file. It will allow the user to search for a patient using their Patient ID or name. Once the patient is found, the program will display their personal information and medical history, including visit dates, diagnoses, treatments, doctor’s names, and notes. It will organize the records according to each patient’s checkup history so doctors can easily review previous visits and monitor their progress. If the patient cannot be found, the system will display a message saying that no records were found.

Program Flow:

- Start the program.
- Load patient records from the JSON file.
- Ask the user to enter a Patient ID or name.
- Search for the matching patient record.
  - If found:
    - Display the patient’s information.
    - Display the patient’s medical history and checkup records.
  - If not found, display a “Patient not found” message.
- End the program.

### Pseudocode  

```
START
             // Retrieve the JSON file
             LOAD AND DECODE "patients. json" INTO raw_data
             DECODE raw_data INTO patients_array
             // Process every record in the list
             ITERATE THROUGH EACH record IN patients_array

              OUTPUT "patient_id: " + record. pati
              OUTPUT "name: " + record. name
              OUTPUT "age: " + record. age
              OUTPUT "gender: " + record. gender
              OUTPUT "visits:"

              // Process every entry inside the i
              ITERATE THROUGH EACH item IN record.visits
          
                OUTPUT "  - visit_date: " + item.visit_date
                OUTPUT "    diagnosis: " + item.diagnosis
                OUTPUT "    treatment: " + item.treatment
                OUTPUT "    doctor: " + item.doctor
                OUTPUT "    notes: " + item.notes
           
           
              END ITERATE

          END ITERATE
END
```


### Flowchart  
<img width="340" height="606" alt="Screenshot 2026-12-07 at 10 02 05 PM" src="https://github.com/user-attachments/assets/f8e894bb-c05d-4ea1-8655-ecc09590c28e" />

---

## 📂 GitHub Repository Link  
Paste your GitHub repository link here:  
`[https://github.com/username/project-proposal](https://github.com/AbrienneJames/CS2Dahlia_Group2_DigitalHealthRecords)`  

---
