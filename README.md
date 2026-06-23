# NYC 311 Service Requests Analysis
 
## How to Run
 
1. Make sure you have Python 3 installed.
2. Navigate to this folder in your terminal.
3. Run the script:
 
python3 analysis.py
 
Output will be saved to `output.txt`. The console will confirm when the file has been written.
 
## What This Script Does
 
This script reads the `nyc_311_requests.csv` dataset and generates a summary report about NYC 311 service requests. It counts open requests, finds the most common complaint type, and tallies requests by borough and by complaint type. It also identifies the borough with the most open requests, computes each borough's closure rate as a percentage, and lists the top 3 boroughs by total requests. All results are written to `output.txt`.
 
## Dependencies
 
This script uses only Python's built-in libraries: `csv`.
 
## Notes
 
Closure rate is calculated as (closed requests / total requests) × 100, rounded to one decimal place. Boroughs with no closed requests default to 0%. When sorting boroughs that are tied on count, ties are broken alphabetically.