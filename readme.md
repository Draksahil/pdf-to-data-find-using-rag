<!-- RFP Extractor -->

A minimal Python project that parses bid PDFs/HTML, extracts required fields with rule‑based logic, and generates one JSON per Bid folder using a single 20‑field schema mandated by the assignment.

<!-- Requirements -->
Python 3.10+

Virtual environment recommended


<!-- Setup -->

python -m venv .venv
# Windows PowerShell:
.\.venv\Scripts\Activate
pip install -r requirements.txt



<!-- Folder structure -->

rfp_extractor/
  inputs/
    bid1/
      JA-207652-Student-and-Staff-Computing-Devices-FINAL.pdf
      Addendum-1-RFP-JA-207652-Student-and-Staff-Computing-Devices.pdf
      Addendum-2-RFP-JA-207652-Student-and-Staff-Computing-Devices.pdf
      Student-and-Staff-Computing-Devices-__SOURCING-168884__-Bid-Information-3-_-BidNet-Direct.html
    bid2/
      PORFP_-_Dell_Laptop_Final.pdf
      Dell-Laptops-w_Extended-Warranty-Bid-Information-3-_-BidNet-Direct.html
      Contract_Affidavit.pdf
      Dell_Laptop_Specs.pdf
      Mercury_Affidavit.pdf
  outputs/
    bid1.json
    bid2.json
  src/
    __init__.py
    main.py
    schema.py
    parsers.py
    extract_rules.py
  .env
  requirements.txt
  readme.md

  <!-- Schema (single 20‑field JSON) -->

All outputs use the exact same 20 keys below, keeping empty strings if a value is not found, to match the assignment’s “structured information” requirement.​

Bid_Number​

Title​

Due_Date​

Bid_Submission_Type

Term_of_Bid​

Pre_Bid_Meeting​

Installation​

Bid_Bond_Requirement​

Delivery_Date​

Payment_Terms​

Any_Additional_Documentation_Required​

MFG_for_Registration​

Contract_or_Cooperative_to_use​

Model_no​

Part_no​

Product​

contact_info​

company_name​

Bid_Summary​

Product_Specification

<!-- Configuration -->
    <!-- bid1 -->
    INPUT_BASE=inputs
    TARGET=bid1

<!-- run -->

    python src/main.py

    <!-- bid2 -->
    # PowerShell
    $env:TARGET="bid2"
  
  <!-- run -->

    python src/main.py


<!-- What the extractor does -->

    Reads all PDFs and HTMLs inside the selected Bid folder, preserving each file’s text separately for accurate field detection and mapping to the unified schema keys required by the assignment.​

Bid 1 specifics: due date comes from Addendum 2 (“July 9, 2024 at 2:00 PM CST”), pre‑bid meeting from the RFP header, and installation requires white glove services with etching on laptops only as clarified in Addendum 1, with buyer and procurement contacts captured from the RFP and BidNet page.​

Bid 2 specifics: submission is via eMMA only, due is June 10, 2024 at 2:00 PM EDT per the BidNet page, delivery is within 45 days of award, invoices are due within 10 days of delivery, SBR applies, master contract 060B5400007 applies, and product lines/specs come from the PORFP and the Dell spec PDF with affidavits required as listed.

<!-- Outputs -->

    Exactly two JSON files are produced for the assignment: outputs/bid1.json and outputs/bid2.json, each containing the same 20 keys with values extracted from all documents in the corresponding Bid folder, leaving missing values as empty strings to satisfy the “predefined format” requirement.

