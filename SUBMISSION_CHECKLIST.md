# Final submission checklist — Group 118 / V11

Done in this package: domain adaptation; 39-case offline test suite; independent subprocess checks; budget policy and comparison; technical PDF draft; code and unedited offline JSONL logs.

Required before final LMS upload:
- All four names and BITS IDs are entered in report.pdf. Confirm uploader and supply the course-provided BITS-ID calculation if separate from the allocation table (118 -> V11).
- Run two real LLMs with fixed cases, both prompt versions, generation settings, and recovery metrics; verify actual token accounting including model framing. Compare a simpler orchestration baseline and ReAct, and evaluate memory retrieval alternatives, response quality and cost before/after optimization. Log actual results and update PDF.
- Run on BITS Prayogshala, capture genuine screenshots and repeat relevant measurements. Run sessions on distinct actual dates if required; current evidence uses simulated dates in separate processes.
- Have each member own a code component, testing activity, and review another member. Record actual links to commits/PRs and video timestamps.
- Push to GitHub, grant faculty access, tag `assignment-1`; record 12–20 minute Microsoft Stream video with faculty access and equal speaking time; place links on first page of report.
- Verify report at most 10 pages plus appendices; cite sources, disclose all AI help; remove secrets.
- Zip the tagged repository and final report.pdf as `<UPLOADER_BITS_ID>_V11_MP1.zip`. Confirm LMS late-submission availability; brief deadline 28 Nov 2026, 11:59 PM.

Repository created: https://github.com/Vivek29112001/ServiceMate_Apartment_Society_Helpdesk. Push source, verify faculty access and create the required tag after final experiments.

Consolidated release: Groq SDK dependency, Windows JSONL fix, preflight, localhost UI, 39 offline cases, seven mock adapter tests and measured-usage evaluation summaries. The earlier PDF remains a draft; add the updated frontend/SDK architecture and actual model evidence. No live model run has been verified in this environment.
