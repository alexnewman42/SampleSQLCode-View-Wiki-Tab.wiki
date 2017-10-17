This query returns antivirus, encryption, and location information from the database.

SELECT 
   computers.name AS `Computer Name`,
   Locations.Name AS `Location`,
   IFNULL(IFNULL(edfAssigned1.Value,edfDefault1.value),'') AS `BitLocker - Conversion Status`,
   VirusScanners.Name AS `Antivirus Name`,
   Computers.VirusDefs AS `AV Definition Date`,
   IFNULL(IFNULL(edfAssigned2.Value,edfDefault2.value),'') AS `Building`,
   IFNULL(IFNULL(edfAssigned3.Value,edfDefault3.value),'') AS `Room Number`,
   computers.username AS `Computer User`,
   IFNULL(IFNULL(edfAssigned4.Value,edfDefault4.value),'') AS `Telephone Number`
FROM Computers 
LEFT JOIN inv_operatingsystem ON (Computers.ComputerId=inv_operatingsystem.ComputerId)
LEFT JOIN Clients ON (Computers.ClientId=Clients.ClientId)
LEFT JOIN Locations ON (Computers.LocationId=Locations.LocationID)
LEFT JOIN ExtraFieldData edfAssigned1 ON (edfAssigned1.id=Computers.ComputerId AND edfAssigned1.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='6e92703a-a2cf-4a3d-b87b-d5b2f64c2cae'))
LEFT JOIN ExtraFieldData edfDefault1 ON (edfDefault1.id=0 AND edfDefault1.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='6e92703a-a2cf-4a3d-b87b-d5b2f64c2cae'))
LEFT JOIN VirusScanners ON (VirusScanners.VSCanId=Computers.VirusScanner)
LEFT JOIN ExtraFieldData edfAssigned2 ON (edfAssigned2.id=Computers.ComputerId AND edfAssigned2.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='e45fb365-e313-4fcf-9277-2e064257f6b4'))
LEFT JOIN ExtraFieldData edfDefault2 ON (edfDefault2.id=0 AND edfDefault2.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='e45fb365-e313-4fcf-9277-2e064257f6b4'))
LEFT JOIN ExtraFieldData edfAssigned3 ON (edfAssigned3.id=Computers.ComputerId AND edfAssigned3.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='2547a136-941c-4712-aa2d-aa9598763b9a'))
LEFT JOIN ExtraFieldData edfDefault3 ON (edfDefault3.id=0 AND edfDefault3.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='2547a136-941c-4712-aa2d-aa9598763b9a'))
LEFT JOIN ExtraFieldData edfAssigned4 ON (edfAssigned4.id=Computers.ComputerId AND edfAssigned4.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='ba1790ab-d875-4f30-a8a6-69a6b99cee30'))
LEFT JOIN ExtraFieldData edfDefault4 ON (edfDefault4.id=0 AND edfDefault4.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='ba1790ab-d875-4f30-a8a6-69a6b99cee30'))
WHERE 
(Clients.Name = '*******') AND (Locations.Name <> '* Disposal') AND (LOCATIONS.NAME <> '* Duplicates')