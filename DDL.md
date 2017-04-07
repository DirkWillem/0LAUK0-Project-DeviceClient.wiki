Below the DDL (Data Definition Language) is stated for the local device database. The device runs a local instance of MySQL version 5.7.15

```sql
CREATE TABLE DoseHistory
(
    ID INT(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    DoseID INT(11) NOT NULL,
    DispensedTime DATETIME,
    CONSTRAINT DoseHistoryDose FOREIGN KEY (DoseID) REFERENCES Doses (ID) ON DELETE CASCADE ON UPDATE CASCADE
);
CREATE INDEX DoseHistoryDose ON DoseHistory (DoseID);
CREATE TABLE DoseMedications
(
    ID INT(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    Amount INT(11) NOT NULL,
    MedicationID INT(11) NOT NULL,
    DoseID INT(11),
    CONSTRAINT DoseMedicationsMedication FOREIGN KEY (MedicationID) REFERENCES Medications ON DELETE CASCADE ON UPDATE CASCADE,
    CONSTRAINT DoseMedicationsDose FOREIGN KEY (DoseID) REFERENCES Doses (ID) ON DELETE CASCADE ON UPDATE CASCADE
);
CREATE INDEX DoseMedicationsDose ON DoseMedications (DoseID);
CREATE INDEX DoseMedicationsMedication ON DoseMedications (MedicationID);
CREATE TABLE Doses
(
    ID INT(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    Title VARCHAR(255) NOT NULL,
    Description TEXT,
    DispenseAfter TIME,
    DispenseBefore TIME
);
CREATE TABLE Medications
(
    ID INT(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    Title VARCHAR(255) NOT NULL,
    Description TEXT
);
CREATE TABLE PRNHistory
(
    ID INT(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    PRNMedicationID INT(11) NOT NULL,
    DispensedTime DATETIME DEFAULT CURRENT_TIMESTAMP NOT NULL,
    CONSTRAINT PRNHistoryPRNMedication FOREIGN KEY (PRNMedicationID) REFERENCES PRNMedications ON DELETE CASCADE ON UPDATE CASCADE
);
CREATE INDEX PRNHistoryPRNMedication ON PRNHistory (PRNMedicationID);
CREATE TABLE PRNMedications
(
    ID INT(11) PRIMARY KEY NOT NULL AUTO_INCREMENT,
    Description TEXT,
    MedicationID INT(11) NOT NULL,
    MaxDaily INT(11),
    Mininterval INT(11),
    CONSTRAINT PRNMedicationsMedication FOREIGN KEY (MedicationID) REFERENCES Medications ON DELETE CASCADE ON UPDATE CASCADE
);
CREATE INDEX PRNMedicationsMedication ON PRNMedications (MedicationID);
```