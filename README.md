<h1 align="center">Cruise</h1>
<p align="center">Financial software &nbsp; / &nbsp; Autonomous systems &nbsp; / &nbsp; Applied statistics</p>

I started building finance tools to get out of maintaining spreadsheets. I still like a good spreadsheet, though. You can click a number and see how it was calculated. I want that same transparency in the software I build.

## Selected projects

### [Aurum](https://github.com/CruiseCao13/aurum) &nbsp; · &nbsp; Personal finance

Aurum brings cash, investments and liabilities into one view. From a change in net worth, you can follow the balance back to an account and inspect the transactions behind it.

The trickiest part is deciding when two records describe the same event. A payslip and a bank deposit can arrive in separate imports. Aurum links both documents to **one income entry** and keeps both originals attached. If the match is uncertain, it stays open for review while the rest of the import goes through.

[Mobile walkthrough](https://github.com/CruiseCao13/aurum#on-your-phone) &nbsp; · &nbsp; [Matching rules](https://github.com/CruiseCao13/aurum#one-payday-two-records) &nbsp; · &nbsp; [Run the demo](https://github.com/CruiseCao13/aurum#run-the-demo)

### [Company Research with OpenBB](https://github.com/CruiseCao13/openbb-company-research-tool) &nbsp; · &nbsp; Python & Rust

I use this to put together a first research memo on a company. A bank and a chipmaker can have similar revenue growth and still call for very different questions. The tool builds a company profile before choosing which figures to examine.

Python adapters capture a snapshot of the source data. The Rust engine uses that snapshot to generate a Markdown memo and an HTML dashboard. I keep the AI interpretation and the validation report in separate files so I can review them side by side.

### [PX4 Autonomous Rover](https://github.com/CruiseCao13/PX4-Autonomous-Ground-Vehicle) &nbsp; · &nbsp; Vehicle control

I built a rover around a Pixhawk 6C flight controller, integrated the drive and steering systems, and tested waypoint navigation and automatic return in the field.

The rover reached its waypoints but ran wide on turns. At five test locations I measured **1–2 m of GNSS positioning error**. That figure tells me how accurately the receiver could locate the rover. To measure how closely it followed a bend, I’d need to compare the recorded track with the planned path. That’s the first test I’d repeat.

[Hardware integration](https://github.com/CruiseCao13/PX4-Autonomous-Ground-Vehicle#prototype-and-hardware-integration) &nbsp; · &nbsp; [Field tests](https://github.com/CruiseCao13/PX4-Autonomous-Ground-Vehicle#experimental-evidence)

---

**On my desk** &nbsp; Probability and statistical inference, with Python and R.
