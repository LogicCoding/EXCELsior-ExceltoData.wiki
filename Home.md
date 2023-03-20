Welcome to the EXCELsior-ExceltoData wiki!

USER MANUAL/DEPLOYMENT GUIDE:
1. git clone https://github.com/LogicCoding/EXCELsior-ExceltoData.git
2. In another directory outside of EXCELsior, git clone https://github.com/melaasar/firesat.git
3. cd firesat
4. ./gradlew startFuseki
5. ./gradlew query
6. In another terminal window, cd to EXCELsior-ExceltoData/EXCELsior/backend/
7. If node is not installed, install node at https://nodejs.dev/en/download/
8. Run the command `node EXCELsior.js`
9. In another terminal window, cd to EXCELsior-ExceltoData/EXCELsior/excelsior-app/
10. npm i reactstrap react-step-wizard react-router-dom axios react-form-stepper react-icons
11. npm start

APPLICATION WALKTHROUGH:
<img width="644" alt="Screen Shot 2023-03-19 at 8 35 29 PM" src="https://user-images.githubusercontent.com/64994280/226240714-be198171-6f26-471c-9700-8f7073241bfa.png">

Download: Download data in .csv form from a query on a graph database.
1. Upload Database URL
<img width="834" alt="Screen Shot 2023-03-19 at 8 37 45 PM" src="https://user-images.githubusercontent.com/64994280/226240964-4e037a30-a862-475e-b881-500ff307f463.png">
2. Select class to query
<img width="834" alt="Screen Shot 2023-03-19 at 8 39 05 PM" src="https://user-images.githubusercontent.com/64994280/226241135-a52f3eaa-79bc-401a-804c-6c6b1e087529.png">
3. Select attributes to query
<img width="829" alt="Screen Shot 2023-03-19 at 8 39 41 PM" src="https://user-images.githubusercontent.com/64994280/226241197-83c42ff5-2ecb-49ae-8d47-e9bce664fb67.png">
4. Review and Download Results
<img width="834" alt="Screen Shot 2023-03-19 at 8 40 11 PM" src="https://user-images.githubusercontent.com/64994280/226241249-69929e8b-adc8-4983-9728-2c9cdcfdff21.png">
5. Finish to Return Home

Upload: Update or Upload Values from .csv into a graph database.
1. Upload a .csv file containing necessary data
<img width="833" alt="Screen Shot 2023-03-19 at 8 41 50 PM" src="https://user-images.githubusercontent.com/64994280/226241455-dfa865aa-c75a-4fa6-964c-86e8183145a0.png">
2. (Optional) Provide label mappings, and/or provide correct URIs
<img width="834" alt="Screen Shot 2023-03-19 at 8 42 43 PM" src="https://user-images.githubusercontent.com/64994280/226241556-9aa976f1-1cd3-4749-a054-290ea2cc877b.png">
3. Enter database update endpoint
<img width="834" alt="Screen Shot 2023-03-19 at 8 43 15 PM" src="https://user-images.githubusercontent.com/64994280/226241612-b2df480a-c7eb-43e8-bc39-813935178579.png">
4. Select Update to update graph database
<img width="832" alt="Screen Shot 2023-03-19 at 8 43 32 PM" src="https://user-images.githubusercontent.com/64994280/226241649-7b2ca28e-225c-410d-92ee-a62284ccf611.png">
5. Finish to Return Home