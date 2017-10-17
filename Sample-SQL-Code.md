This query returns warranty and location information from the database.


SELECT 
   computers.name AS `Computer Name`,
   plugin_warrantymaster_aux.PurchaseDate,
   Locations.Name AS `Location`,
   IFNULL(IFNULL(edfAssigned2.Value,edfDefault2.value),'') AS `Building`,
   IFNULL(IFNULL(edfAssigned3.Value,edfDefault3.value),'') AS `Room Number`,
   IFNULL(IFNULL(edfAssigned4.Value,edfDefault4.value),'') AS `Telephone Number`

FROM Computers 
LEFT JOIN inv_operatingsystem ON (Computers.ComputerId=inv_operatingsystem.ComputerId)
LEFT JOIN Clients ON (Computers.ClientId=Clients.ClientId)
LEFT JOIN Locations ON (Computers.LocationId=Locations.LocationID)
LEFT JOIN plugin_warrantymaster_aux ON (Computers.ComputerId=plugin_warrantymaster_aux.ComputerId)
LEFT JOIN ExtraFieldData edfAssigned1 ON (edfAssigned1.id=Computers.ComputerId and edfAssigned1.ExtraFieldId =(Select ExtraField.id FROM ExtraField WHERE LTGuid='ecc9a591-74e8-4d9f-870d-421d475fbf8f'))
LEFT JOIN ExtraFieldData edfDefault1 ON (edfDefault1.id=0 and edfDefault1.ExtraFieldId =(Select ExtraField.id FROM ExtraField WHERE LTGuid='ecc9a591-74e8-4d9f-870d-421d475fbf8f'))
LEFT JOIN ExtraFieldData edfAssigned2 ON (edfAssigned2.id=Computers.ComputerId AND edfAssigned2.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='e45fb365-e313-4fcf-9277-2e064257f6b4'))
LEFT JOIN ExtraFieldData edfDefault2 ON (edfDefault2.id=0 AND edfDefault2.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='e45fb365-e313-4fcf-9277-2e064257f6b4'))
LEFT JOIN ExtraFieldData edfAssigned3 ON (edfAssigned3.id=Computers.ComputerId AND edfAssigned3.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='2547a136-941c-4712-aa2d-aa9598763b9a'))
LEFT JOIN ExtraFieldData edfDefault3 ON (edfDefault3.id=0 AND edfDefault3.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='2547a136-941c-4712-aa2d-aa9598763b9a'))
LEFT JOIN ExtraFieldData edfAssigned4 ON (edfAssigned4.id=Computers.ComputerId AND edfAssigned4.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='ba1790ab-d875-4f30-a8a6-69a6b99cee30'))
LEFT JOIN ExtraFieldData edfDefault4 ON (edfDefault4.id=0 AND edfDefault4.ExtraFieldId =(SELECT ExtraField.id FROM ExtraField WHERE LTGuid='ba1790ab-d875-4f30-a8a6-69a6b99cee30'))


WHERE Clients.Name = '********' AND Locations.Name <> '* Disposal' AND Locations.Name <> '* Duplicates' AND (IFNULL(IFNULL(edfAssigned1.Value,edfDefault1.value),'') <> 'Dispose');
