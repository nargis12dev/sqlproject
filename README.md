#CREATE DATABASE CrimeRecordDB;
GO
USE CrimeRecordDB;
GO
CREATE TABLE Officers (
    OfficerID INT IDENTITY PRIMARY KEY,
    OfficerName VARCHAR(100),
    Rank VARCHAR(50),
    AreaAssigned VARCHAR(100),
    IsActive BIT DEFAULT 1
);
CREATE TABLE Criminals (
    CriminalID INT IDENTITY PRIMARY KEY,
    FullName VARCHAR(100),
    Age INT,
    Gender VARCHAR(10),
    Address VARCHAR(200)
);
CREATE TABLE CrimeTypes (
    CrimeTypeID INT IDENTITY PRIMARY KEY,
    CrimeName VARCHAR(100)
);
CREATE TABLE FIRs (
    FIRID INT IDENTITY PRIMARY KEY,
    CrimeTypeID INT,
    Area VARCHAR(100),
    FIRDate DATE,
    OfficerID INT,
    FOREIGN KEY (CrimeTypeID) REFERENCES CrimeTypes(CrimeTypeID),
    FOREIGN KEY (OfficerID) REFERENCES Officers(OfficerID)
);
CREATE TABLE Criminal_FIR (
    CriminalID INT,
    FIRID INT,
    PRIMARY KEY (CriminalID, FIRID),
    FOREIGN KEY (CriminalID) REFERENCES Criminals(CriminalID),
    FOREIGN KEY (FIRID) REFERENCES FIRs(FIRID)
);
INSERT INTO Officers (OfficerName, Rank, AreaAssigned)
VALUES 
('Ali Khan', 'Inspector', 'Gulshan'),
('Sara Ahmed', 'Sub Inspector', 'Defence');

INSERT INTO CrimeTypes (CrimeName)
VALUES ('Theft'), ('Robbery'), ('Cyber Crime');

INSERT INTO Criminals (FullName, Age, Gender, Address)
VALUES 
('Ahmed Raza', 30, 'Male', 'Karachi'),
('Usman Ali', 25, 'Male', 'Lahore');

INSERT INTO FIRs (CrimeTypeID, Area, FIRDate, OfficerID)
VALUES 
(1, 'Gulshan', '2025-01-05', 1),
(2, 'Defence', '2025-01-07', 2);

INSERT INTO Criminal_FIR VALUES (1,1), (2,2);

SELECT Area, COUNT(*) AS TotalCrimes
FROM FIRs
GROUP BY Area;
SELECT ct.CrimeName, COUNT(*) AS TotalCases
FROM FIRs f
JOIN CrimeTypes ct ON f.CrimeTypeID = ct.CrimeTypeID
GROUP BY ct.CrimeName;
SELECT o.OfficerName, COUNT(f.FIRID) AS AssignedCases
FROM Officers o
LEFT JOIN FIRs f ON o.OfficerID = f.OfficerID
GROUP BY o.OfficerName;
CREATE VIEW CrimeByArea AS
SELECT Area, COUNT(*) AS TotalCrimes
FROM FIRs
GROUP BY Area;
SELECT * FROM CrimeByArea;
SELECT * FROM Criminals;
SELECT * FROM FIRs;
SELECT 
    f.FIRID,
    ct.CrimeName,
    f.Area,
    f.FIRDate,
    o.OfficerName
FROM FIRs f
JOIN CrimeTypes ct ON f.CrimeTypeID = ct.CrimeTypeID
JOIN Officers o ON f.OfficerID = o.OfficerID;
SELECT Area, COUNT(*) AS TotalCrimes
FROM FIRs
GROUP BY Area;
SELECT ct.CrimeName, COUNT(*) AS TotalCases
FROM FIRs f
JOIN CrimeTypes ct ON f.CrimeTypeID = ct.CrimeTypeID
GROUP BY ct.CrimeName;
SELECT 
    o.OfficerName,
    COUNT(f.FIRID) AS AssignedCases
FROM Officers o
LEFT JOIN FIRs f ON o.OfficerID = f.OfficerID
GROUP BY o.OfficerName;
SELECT 
    c.FullName,
    ct.CrimeName,
    f.Area,
    f.FIRDate
FROM Criminals c
JOIN Criminal_FIR cf ON c.CriminalID = cf.CriminalID
JOIN FIRs f ON cf.FIRID = f.FIRID
JOIN CrimeTypes ct ON f.CrimeTypeID = ct.CrimeTypeID;
SELECT * FROM CrimeByArea;









CREATE DATABASE CrimeRecordDB;
GO
USE CrimeRecordDB;
GO
CREATE TABLE Officers (
    OfficerID INT IDENTITY PRIMARY KEY,
    OfficerName VARCHAR(100),
    Rank VARCHAR(50),
    AreaAssigned VARCHAR(100),
    IsActive BIT DEFAULT 1
);
CREATE TABLE Criminals (
    CriminalID INT IDENTITY PRIMARY KEY,
    FullName VARCHAR(100),
    Age INT,
    Gender VARCHAR(10),
    Address VARCHAR(200)
);
CREATE TABLE CrimeTypes (
    CrimeTypeID INT IDENTITY PRIMARY KEY,
    CrimeName VARCHAR(100)
);
CREATE TABLE FIRs (
    FIRID INT IDENTITY PRIMARY KEY,
    CrimeTypeID INT,
    Area VARCHAR(100),
    FIRDate DATE,
    OfficerID INT,
    FOREIGN KEY (CrimeTypeID) REFERENCES CrimeTypes(CrimeTypeID),
    FOREIGN KEY (OfficerID) REFERENCES Officers(OfficerID)
);
CREATE TABLE Criminal_FIR (
    CriminalID INT,
    FIRID INT,
    PRIMARY KEY (CriminalID, FIRID),
    FOREIGN KEY (CriminalID) REFERENCES Criminals(CriminalID),
    FOREIGN KEY (FIRID) REFERENCES FIRs(FIRID)
);
INSERT INTO Officers (OfficerName, Rank, AreaAssigned)
VALUES 
('Ali Khan', 'Inspector', 'Gulshan'),
('Sara Ahmed', 'Sub Inspector', 'Defence');

INSERT INTO CrimeTypes (CrimeName)
VALUES ('Theft'), ('Robbery'), ('Cyber Crime');

INSERT INTO Criminals (FullName, Age, Gender, Address)
VALUES 
('Ahmed Raza', 30, 'Male', 'Karachi'),
('Usman Ali', 25, 'Male', 'Lahore');

INSERT INTO FIRs (CrimeTypeID, Area, FIRDate, OfficerID)
VALUES 
(1, 'Gulshan', '2025-01-05', 1),
(2, 'Defence', '2025-01-07', 2);

INSERT INTO Criminal_FIR VALUES (1,1), (2,2);

SELECT Area, COUNT(*) AS TotalCrimes
FROM FIRs
GROUP BY Area;
SELECT ct.CrimeName, COUNT(*) AS TotalCases
FROM FIRs f
JOIN CrimeTypes ct ON f.CrimeTypeID = ct.CrimeTypeID
GROUP BY ct.CrimeName;
SELECT o.OfficerName, COUNT(f.FIRID) AS AssignedCases
FROM Officers o
LEFT JOIN FIRs f ON o.OfficerID = f.OfficerID
GROUP BY o.OfficerName;
CREATE VIEW CrimeByArea AS
SELECT Area, COUNT(*) AS TotalCrimes
FROM FIRs
GROUP BY Area;
SELECT * FROM CrimeByArea;
SELECT * FROM Criminals;
SELECT * FROM FIRs;
SELECT 
    f.FIRID,
    ct.CrimeName,
    f.Area,
    f.FIRDate,
    o.OfficerName
FROM FIRs f
JOIN CrimeTypes ct ON f.CrimeTypeID = ct.CrimeTypeID
JOIN Officers o ON f.OfficerID = o.OfficerID;
SELECT Area, COUNT(*) AS TotalCrimes
FROM FIRs
GROUP BY Area;
SELECT ct.CrimeName, COUNT(*) AS TotalCases
FROM FIRs f
JOIN CrimeTypes ct ON f.CrimeTypeID = ct.CrimeTypeID
GROUP BY ct.CrimeName;
SELECT 
    o.OfficerName,
    COUNT(f.FIRID) AS AssignedCases
FROM Officers o
LEFT JOIN FIRs f ON o.OfficerID = f.OfficerID
GROUP BY o.OfficerName;
SELECT 
    c.FullName,
    ct.CrimeName,
    f.Area,
    f.FIRDate
FROM Criminals c
JOIN Criminal_FIR cf ON c.CriminalID = cf.CriminalID
JOIN FIRs f ON cf.FIRID = f.FIRID
JOIN CrimeTypes ct ON f.CrimeTypeID = ct.CrimeTypeID;
SELECT * FROM CrimeByArea;
