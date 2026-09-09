Welcome to the WritingStyleGuide wiki!

For a long time it's been recognized that the RHSG needs some TLC. This is the first step towards applying that TLC.

# Design.xml Chapter: Detailed Analysis and Reorganization Recommendations

## Executive Summary

The Design chapter in the Red Hat Technical Writing Style Guide is **1,666 lines** and covers an extremely diverse range of topics—from heading capitalization to command syntax to product naming conventions. This analysis identifies natural chapter breaks and proposes a reorganization into **4-5 focused chapters** that would improve discoverability, maintainability, and coherence.

**Key Finding**: The "Documenting the User Interface" section alone is **551 lines** (33% of the entire chapter) and contains multiple major topics that deserve chapter-level treatment.

---

## Current Structure Analysis

### File Organization

Design.xml has a unique structure:
- **Line 8**: XIncludes `Book_Design.xml` as a `<section>` (not properly nested as a chapter)
- **Lines 9-1666**: Main Design chapter content

### Top-Level Sections (9 total)

| Line | Size (lines) | Section ID | Title |
|------|--------------|------------|-------|
| 9 | 139 | `heading-styles` | Heading Styles |
| 149 | 6 | `documenting-fonts` | Documenting Fonts |
| **156** | **551** | **`documenting-ui`** | **Documenting the User Interface** |
| 708 | 30 | `view-edit-files` | Describing How to View and Edit Files |
| 739 | 155 | `use-hostnames-correctly` | Using Host and Usernames Correctly |
| 895 | 39 | `refer-file-systems` | Referring to File-system Names |
| 935 | 162 | `refer-object-names` | Referring to Object Names |
| 1098 | 121 | `naming-object-classes` | Naming of Object Classes |
| 1220 | 447 | `abbreviations-correctly` | Using Abbreviations, Acronyms... |

**Plus additional sections (1172-1666):**
- Documenting Currencies (13 lines)
- Using Company, Product, and Brand Names Correctly (65 lines)
- Using Non-breaking Spaces (90 lines)
- Using Version Numbers Correctly (60 lines)
- Using Admonitions (47 lines)
- Making Recommendations (29 lines)
- Citing Other Works (59 lines)

