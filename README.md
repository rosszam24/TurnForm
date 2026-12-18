# TurnForm

**Custom plunge inserts for turning, designed from your part in Autodesk® Fusion.**

TurnForm brings custom form tooling to turning in Fusion. It reads the part and 
stock from a turning setup, works out the profile a radially plunging insert has 
to carry, previews the plunge in 3D, and produces everything needed to make the 
insert: a 3D model, a DXF profile and a dimensioned PDF drawing.

## Get TurnForm

TurnForm is free on the Autodesk App Store:
**[TurnForm on the Autodesk App Store](https://apps.autodesk.com/)** *(link added
once the listing is published)*

After installing, the **Form Tool** button is in **Manufacture > Turning**, in
the **Turning** panel next to Groove.

## What it does

- **Reads the turning setup:** the spindle axis, the part and the stock size.
- **Finds the form:** the outer profile of the part that a radial plunge can
  reach, as exact lines and arcs.
- **Designs the insert:** a rectangular blank whose cutting edge is that
  profile, with front clearance, optional top rake and optional non-cutting
  shoulders.
- **Previews the plunge:** a slider moves the insert from the approach
  position to full depth and removes stock as it goes.
- **Creates the outputs** when you click OK:
  - an insert component (rake-face sketch and solid body) placed in your design;
  - optionally, a final stock body: the bar as it is left after the plunge;
  - a DXF of the insert profile;
  - a PDF drawing on a B-size sheet: dimensioned rake-face view, side view,
    node coordinate table, tool data, plunge data and title block.

TurnForm does not write G-code. Feed, speed, dwell and plunge time are
recorded on the drawing for whoever programs the cut.

## Requirements

- Autodesk Fusion with the Manufacture workspace.
- Windows. *(macOS: not yet tested.)*
- A turning setup with the part as the model and the stock defined.

## Quick start

1. Model the part and create a **turning setup** for it (Manufacture > Turning >
   Setup). Select the part as the model and define the stock.
2. Click **Form Tool** in the Turning panel.
3. **Form region:** every outside face of the part is selected to start with.
   Deselect faces at either end to shorten the form, or type the two Z limits.
4. **Insert blank:** set the blank length, thickness, front clearance and top rake.
5. **Plunge data:** check the stock diameter and enter the feed, speed and dwell.
6. **Preview:** drag *Plunge position* to watch the insert plunge.
7. **Output:** choose what to create and where to save the files, then click **OK**.

The summary at the bottom of the dialog shows the insert's size and any
manufacturability notes, such as radial walls with no side clearance. OK stays
disabled while the insert cannot be designed, and the summary says why.

Hover over any input in the dialog for an explanation of what it does.

## Tips

- **Draw the cutting edge yourself:** select sketch curves under
  *Cutting edge (sketch)* instead of using the part. Draw them on a plane
  through the spindle axis, at the true diameters, as the shape to leave on the
  stock. This also works on a plain bar with no part modelled.
- **Face or cut off past center:** under *Cut past part end*, a diameter of 0
  cuts to the center. A negative diameter goes past center, the same way as a
  negative X diameter in a lathe program. On the chuck side this cuts the part off the bar.
- **Wider blank:** *Extra blank width* adds a non-cutting shoulder, for
  example to match a standard blank or holder width.

## Limits

- OD radial plunge only: no ID, face or angled plunges.
- Rectangular blanks only: no dovetail or circular form tools.
- Features that are not round (hex heads, modelled threads, flats) are reduced
  to their largest diameter at each position along the axis.
- Running TurnForm again adds a new insert component; it does not replace an
  earlier one.

## Support

Found a problem or have a question?
**https://github.com/rosszam24/TurnForm/issues**
or email rzam24@gmail.com.

A report is easiest to act on when it includes:

- your Fusion version (Help > About) and TurnForm version (the log line
  `[TurnForm] TurnForm 1.0.0 started ...` shows it, see below);
- what you did, what you expected and what happened;
- a screenshot of the dialog, if it helps;
- any lines that start with `[TurnForm]` in Fusion's log file. On Windows the
  log is in `%LOCALAPPDATA%\Autodesk\Autodesk Fusion 360\<id>\logs\`
  (the newest `AppLogFile` file). Check them before posting: they can contain
  file paths and component names.

## Privacy

TurnForm collects, sends and shares no information. See the
**https://github.com/rosszam24/TurnForm/blob/main/PRIVACY.md**.

## Version history

| Version | Date | Changes |
| --- | --- | --- |
| 1.0.0 | *release date* | First release on the Autodesk App Store. |

---

Autodesk and Fusion are registered trademarks or trademarks of Autodesk, Inc.
in the USA and other countries. TurnForm is an independent add-in and is not
made, endorsed or supported by Autodesk, Inc.
