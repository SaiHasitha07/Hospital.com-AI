# Hospital.com — Emergency Care Access
 
> Find the right hospital in an emergency in 3 steps, not 6.
 
**Live demo:** https://hospital-emergency-c-v44r.bolt.host/
 
> **Status: working prototype built on simulated data.** The hospitals, bed counts and distances in this demo are illustrative, not real-time or real hospital data.
 
---
 
## The problem
 
In an emergency, finding the right hospital is slow and fragmented. People call helplines, search Google or ask around, and they rarely know which nearby hospital has the right emergency capability and a free bed. Every minute spent searching is lost time.
 
## The solution
 
Hospital.com turns a 6-step manual search into 3 steps:
 
1. **Enter the emergency** (type of emergency and location)
2. **Get a ranked recommendation** with a clear reason for each match
3. **Navigate** to the chosen hospital
 
## How the ranking works
 
Each hospital gets a weighted score across five factors:
 
| Factor | Weight |
|---|---|
| Proximity | 30% |
| Emergency capability | 25% |
| Bed availability | 20% |
| Travel time | 15% |
| Suitability | 10% |
 
The app shows why each hospital ranked where it did, so the recommendation is transparent and not a black box.
 
## Product strategy (the part behind the code)
 
- **Research:** mapped the current process through secondary research and informal interviews.
- **Market sizing:** bottom-up TAM of about ₹15–30 Cr/year (target hospital count × average spend per partner). This is an illustrative estimate at full adoption.
- **Users:** 3 personas.
- **Competitive benchmark:** Google Search, aggregators and emergency helplines.
- **Go-to-market:** B2B-first (hospital partnerships first to reach revenue faster), then a phased B2C rollout.
 
## Tech stack
 
- Built with [Bolt](https://bolt.new)
- Frontend: `<fill in: e.g. React, TypeScript, Vite, Tailwind CSS>`
- Data: simulated hospital dataset
 
## Run locally
 
```bash
git clone https://github.com/SaiHasitha07/hospital-emergency-care-access.git
cd hospital-emergency-care-access
npm install
npm run dev
```
 
Then open the local URL printed in the terminal (usually http://localhost:5173).
 
## Limitations and next steps
 
- Uses simulated data. Real use would need live bed-availability feeds from hospitals.
- Scoring weights are set by judgment. They should be validated with emergency-care professionals.
- Next: integrate real hospital data and a maps API for live travel time, add user feedback, and pilot with a small set of partner hospitals.
 
## Author
 
**Sai Hasitha Kummari**
B.Tech, Civil Engineering, IIT Madras
[LinkedIn](https://www.linkedin.com/in/hasitha07) · [GitHub](https://github.com/SaiHasitha07)
 
