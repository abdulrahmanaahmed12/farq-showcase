# Farq (فرق): salary changes, caught early

**Live:** https://farq.abdulrahmanbh.com

A small tool for businesses that keep payroll in a spreadsheet. Give it last month and this month, and it lists who got a different salary, who joined and who left, with the last day to report a wage change (one date for everyone, or its own date for each change) under the Bahrain rule that starts in January 2027. Companies with several branches can add each branch’s file to the same month.

- Shows who changed bank account, and accounts shared by two people
- Checks one month on its own before it is paid
- Cost by department, and every saved month in one Excel file
- Files are read in the browser and never uploaded
- Arabic and English, laptop and phone, works offline
- Excel, CSV, PDF and calendar exports

![Comparison on a laptop](images/laptop.png)
![النسخة العربية](images/laptop-arabic.png)

<img src="images/phone-arabic.png" width="300" alt="Arabic on a phone"> <img src="images/phone.png" width="300" alt="English on a phone">

Sample names and amounts are invented.

Built with TypeScript and Vite, hosted as static files on Cloudflare.
