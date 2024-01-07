## Domain Model
### UML Class Diagram
![384465634_1991481354556026_3638394306165895259_n](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/221e6e02-4057-465b-9cbf-760e7fe9dcea)

## Constraints
1. For all hotel employees, their emails must end in @ap.com.
```javascript
for each hotelEmployee:
email.contains(“@ap.com”)
```
2. For all managers, their emails must be manager@ap.com.
```javascript
for each Manager:
email.equals(“manager@ap.com”)
```
3. A room number in the hotel has to be 1 or larger.
```javascript
for each Asset:
if roomNumber != null
then roomNumber > 0
```
4. If a maintenance ticket does not require a manager's approval, and is marked as resolved, then the ticket is closed.
```javascript
for each MaintenanceTicket:
(not requiresManagerApproval and isResolved) implies (not isOpen)
```
5. There can only be one manager in the Asset Plus application.
```javascript
for each AssetPlus: size of (select u from users such that u is kind of Manager) == 1
```
## UI Mockups [UI Mockup.pdf](https://github.com/F2023-ECSE223/ecse223-group-project-p1/files/12750206/UI.Mockup.pdf)

1. Update manager password / Add, update, and delete employee. Mathieu Allaire
![image](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/80419887-c7e5-44f8-9695-fe504cdaa780)
![image](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/9ed58d2d-dc27-45bb-b3a1-a0eb8b816cee)

2. Add, update, and delete asset type. Jérôme Desrosiers
![image](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/c667672a-aeab-484d-93a5-a56069bee395)

3. Add, update, and delete asset. Luis Jarquin
![image](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/3f851147-6f70-48ef-8e3b-457dc97a4b56)
![image](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/e236052d-7337-4582-ba9b-55d145eb1115)


4. Add, update, & delete maintenance ticket / Add note to maintenance ticket, update & delete it. Yuri Sorice
![image](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/0acaa18b-a8b4-4b09-91a1-5f35e28ba0f8)

5. Add image to maintenance ticket and delete it. Kevin Li
![image](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/b99acb07-a98d-4f0d-9c58-cf8c1013656f)


6. View status of maintenance tickets for a day / employee / manager. Tessa Hason

![image](https://github.com/F2023-ECSE223/ecse223-group-project-p1/assets/143831174/7801fc41-9562-4b7c-8a9a-92492a086c89)

