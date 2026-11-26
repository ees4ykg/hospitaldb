# HospitalDB – a MongoDB database for patient records, appointments and lab results

A document database modelling a hospital:
patients, staff, appointments (with embedded triage, timestamps and clinical outcomes),
prescriptions and inventory, populated with synthetic data from [Synthea](https://synthea.mitre.org/).

## Data model
![Schema diagram](Database_schema_diagram.png)

Five collections: `Patients`, `Staff`, `Appointments`, `Prescriptions`, `Inventory`.
Clinical data is embedded where it is naturally hierarchical (e.g. lab results inside an
appointment's clinical outcome); prescriptions are referenced rather than embedded because they
link to both appointments and inventory items and can exist without an appointment.
Schema validation (`$jsonSchema`) and indexes are created in `database_creation.ipynb`.

## Use cases (aggregation pipelines)
1. Average emergency length of stay by triage level
2. Appointment volume per staff member (workload classification)
3. Lab-result time series for a chosen patient and test (e.g. glucose)
4. Patients with the most chronic conditions, and the most common chronic conditions
5. Skilled-nursing-facility appointment trends by month and year

## Reproducing
1. Create a free MongoDB Atlas cluster and copy its connection string.
2. `cp .env.example .env` and paste your connection string in, then load it into your environment
   (e.g. `export MONGODB_URI="..."` or use `python-dotenv`).
3. `pip install pymongo pandas numpy matplotlib`
4. Generate data: download the Synthea jar, put `synthea.properties` next to it, then run
   `java -jar synthea-with-dependencies.jar -p 150` (CSV output lands in `output/csv/`).
5. Run, in order: `database_creation.ipynb` → `database_data-uploading.ipynb` →
   `Use_Cases_1_2_4_5.ipynb` and `Use_Case_3.ipynb`.

The full write-up is in `Report.pdf` (LaTeX source in `report/`).

## Authors
Built collaboratively by a team of three. Generative AI use is described in the report.
