# TurnForm Privacy Policy

*Last updated: December 18, 2026*

This policy covers **TurnForm**, an add-in for Autodesk® Fusion that designs
custom plunge form inserts for turning. It explains what information TurnForm
uses, where that information goes, and what you can do about it.

**In short: TurnForm does not collect, send or share any information. It has
no internet connection of its own, no analytics, and no tracking. Everything
it uses stays on your computer and in your own Fusion designs.**

## 1. Information TurnForm uses

TurnForm only uses information that is already in Fusion on your computer, and
only for the purpose shown:

| Information | Where TurnForm gets it | What it is used for |
| --- | --- | --- |
| Your Fusion display name | The signed-in Fusion account | Printed in the DRAWN field of the PDF drawing's title block |
| Document, project and setup names | The open Fusion document | Printed in the title block of the PDF drawing |
| Part, stock and setup geometry | The turning setup you select | Designing the insert, the preview and the output files |
| The output folder you choose | The dialog | Saving the DXF and PDF files |

TurnForm does not read any other files, accounts, contacts or settings.

## 2. Where the information goes

TurnForm stores information in only three places, all under your control:

- **Output files.** The DXF profile and the PDF drawing are saved in the folder
  you choose in the dialog (by default `Documents/TurnForm`). The PDF contains
  the names listed above.
- **Your Fusion design.** When you click OK, TurnForm adds the insert (and, if
  you choose, a final stock body) to your design. These components carry a
  small tag with the TurnForm version, the setup name, the tool name and a few
  dimensions, so TurnForm can recognise its own components later. They are
  saved with your design, like any other part of it.
- **Fusion's log file.** TurnForm writes short diagnostic messages, such as
  "insert component created" or an error description, to Fusion's own local
  log file. These may include file paths and the names of setups and
  components. They contain no other personal information.

**TurnForm itself sends nothing over the internet.** It makes no network
connections, collects no usage statistics and contains no third-party
analytics or advertising code.

## 3. Third parties

TurnForm does not share information with anyone, so no third party receives
information from it.

Two things outside TurnForm have their own policies:

- **Autodesk Fusion.** Your designs, account and Fusion's log files are
  handled by Fusion under the
  [Autodesk Privacy Statement](https://www.autodesk.com/company/legal-notices-trademarks/privacy-statement).
  This includes designs you save to the Autodesk cloud, which will contain any
  components TurnForm added.
- **The Privacy policy link in the TurnForm dialog** opens this page in your
  web browser. The website that hosts this page (GitHub) handles that visit
  under the [GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

## 4. Keeping and deleting information

TurnForm keeps no information of its own and has no server or account, so
there is nothing held by TurnForm to delete. You can remove everything it has
created at any time:

- delete the DXF and PDF files from your output folder;
- delete the insert and final stock components from your Fusion design;
- uninstall TurnForm through the Autodesk App Store or Fusion's
  Scripts and Add-Ins dialog. Uninstalling removes the add-in but does not
  change your designs or output files.

## 5. Your choices

- To keep your name off the drawings, turn off **Export PDF drawing** in the
  dialog, or edit the PDF afterwards.
- You can stop using TurnForm at any time by stopping or uninstalling the
  add-in.

Since TurnForm collects nothing, there is no consent to withdraw and no data to
request. If you have a question about this, use the contact below.

## 6. Changes to this policy

If a future version of TurnForm changes how it handles information, this page
will be updated before that version is released, and the date at the top will
change.

## 7. Contact

Questions about this policy or about TurnForm:

- open an issue at <https://github.com/rosszam24/TurnForm/issues>, or
- email rzam24@gmail.com

---

Autodesk and Fusion are registered trademarks or trademarks of Autodesk, Inc.
in the USA and other countries. TurnForm is an independent add-in and is not
made, endorsed or supported by Autodesk, Inc.

