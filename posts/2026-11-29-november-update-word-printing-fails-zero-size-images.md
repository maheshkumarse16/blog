---
title: "Word documents suddenly will not print after the November update? Blame an image you cannot even see"
date: 2026-11-29
author: Mahesh
type: Known issue
description: "Since the November 2026 security update, some documents fail to print because they contain an image with zero height or width, usually a hidden logo or watermark in a Word template. Microsoft has confirmed it under WI1549472. How to recognise it, find the culprit image, work around it without removing the update, and tell it apart from the hotpatch printer reports."
tags: [Windows 11, Microsoft 365, Vulnerability Management]
---

This one looks like a printer problem, a driver problem and a Word problem all at once, and it is none of those. Users click Print, nothing comes out, and the same printer prints everything else fine. Other documents from the same user work. Only certain documents fail, usually the ones built from company templates.

The cause is the **November 2026 security update**. Microsoft has confirmed that printing can fail for documents containing an image that is rendered with **zero height or width**. Microsoft tracks it as **WI1549472** in the Microsoft 365 admin center under Windows release health.

## What Microsoft says

In Microsoft's words, printing "might fail for documents containing images rendered with a height or width value of zero at the selected printing resolution." The issue mainly shows up in **Microsoft Word** documents printed through the classic Windows graphics path (GDI), but Microsoft says other applications may be affected too.

| | |
|---|---|
| Started with | The November 2026 security updates, released 10 November |
| Client | Windows 10 and later, including Windows 11 24H2, 25H2 and 26H2 |
| Server | Windows Server 2016 and later |
| Tracked as | WI1549472 |
| Fix | Not available at the time of writing. The November preview update, KB5132057, does not list it as fixed |

The phrase "at the selected printing resolution" is the important part. The image does not have to be exactly zero in size. A tiny image, such as a spacer a fraction of a point high, can round down to zero pixels when the printer driver renders it. That is why one document can print on one printer and fail on another with a different resolution setting.

## Why it hits company templates

Invisible images are more common than you would think. Document templates often carry them for watermarks, for anchoring layout, as spacers in headers and footers, or as leftovers from document generation systems. Nobody sees them, so nobody removes them. After the November update, those are exactly the documents that stop printing.

## How to recognise it

* Only some documents fail, and the same printer prints other documents normally.
* The failing documents share a template, a header or a footer.
* The problem started after the November update was installed on the machine that prints, which for shared print servers means the server too.
* Printing the same document from a device that does not have the November update works.

## Find the invisible image

1. Open the failing document in Word.
2. Go to **Home > Select > Selection Pane**. It lists every object in the document body, including hidden ones.
3. Open the header and footer by double clicking at the top of the page, then open the Selection Pane again. Templates often hide the culprit there.
4. Select each object and check its size under **Picture Format > Size**. Look for anything at or near zero height or width.

If the document is long or has many sections, this short Word macro lists every picture and shape smaller than one point in either direction, including those in headers and footers. Press Alt and F11 in Word, insert a module, paste it in and run it.

```vb
Sub FindTinyImages()
    Dim sec As Section, hf As HeaderFooter, shp As Shape, ish As InlineShape
    Dim report As String
    For Each shp In ActiveDocument.Shapes
        If shp.Width < 1 Or shp.Height < 1 Then report = report & "Body shape: " & shp.Name & vbCrLf
    Next shp
    For Each ish In ActiveDocument.InlineShapes
        If ish.Width < 1 Or ish.Height < 1 Then report = report & "Body inline picture" & vbCrLf
    Next ish
    For Each sec In ActiveDocument.Sections
        For Each hf In sec.Headers
            For Each shp In hf.Shapes
                If shp.Width < 1 Or shp.Height < 1 Then report = report & "Header/footer shape: " & shp.Name & vbCrLf
            Next shp
        Next hf
        For Each hf In sec.Footers
            For Each ish In hf.Range.InlineShapes
                If ish.Width < 1 Or ish.Height < 1 Then report = report & "Footer inline picture" & vbCrLf
            Next ish
        Next hf
    Next sec
    If report = "" Then report = "No images under one point found."
    MsgBox report
End Sub
```

Delete the image, or give it a real size, then print again.

## Work around it without removing the update

* **Fix the template, not every document.** If the culprit lives in a company template, correct it once in the template and republish it. New documents will print, and you can fix existing ones as users report them.
* **Save as PDF from Word and print the PDF.** Use **File > Save As** and choose PDF, rather than printing to a PDF printer. Word's own PDF export does not go through the print path, so this is worth testing as a quick fix for a user who needs a printout now.
* **Do not uninstall the November update.** It carries security fixes. Removing it from client devices or print servers to fix one class of documents trades a nuisance for real exposure.
* **Watch the release notes.** Microsoft has not offered a Known Issue Rollback for this one. Check WI1549472 in the admin center and the December security update notes on 8 December.

## A different printing problem: the November hotpatch

Do not confuse this issue with a separate set of reports about the November **hotpatch**, KB5132043. Admins on hotpatch devices have reported every printer, including Microsoft Print to PDF, showing **Not connected**, with the Print Spooler service stopping after a restart. That is a completely different symptom. At the time of writing, Microsoft has not listed it as a known issue on the hotpatch release notes.

If you see that pattern on hotpatch devices, check whether the **Print Spooler** service is running, look in the System event log for Service Control Manager errors about it, and test whether replacing the hotpatch with the standard cumulative update, KB5132061, on a single device clears it.

## What to tell your service desk

* If one document will not print but others do, check for the invisible image before reinstalling drivers or removing printers.
* If every printer on a hotpatch device shows Not connected, that is the spooler issue, not this one, so escalate it.
* Nobody should uninstall the November update as a fix.

<div class="refs" markdown="1">

**References**

1. [Microsoft support article for KB5132061, the November 2026 security update](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/11/kb5132061-windows-11-24h2-25h2-26h2-security-update)
2. [Microsoft support article for KB5132057, the November 2026 preview update](https://support.microsoft.com/en-us/servicing/os/windows-11/2026/11/kb5132057-windows-11-25h2-26h2-update)
3. [Microsoft Windows release health](https://learn.microsoft.com/en-us/windows/release-health/)

</div>
