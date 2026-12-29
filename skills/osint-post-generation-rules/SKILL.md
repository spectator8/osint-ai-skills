---
name: osint-post-generation-rules
description: Guidelines and structure for generating OSINT posts and reports for X (Twitter) based on metadata, dates, images, or videos. Entire post must be strictly in English.
---

# OSINT Post Generation Rules

This skill defines the exact rules and structure for creating OSINT posts for X (Twitter).

## 0. MANDATORY MISMATCH & VISUAL VERIFICATION CHECK (STEP 0 - STOP OR REQUIRED WARNING)

This step has the HIGHEST PRIORITY. Before generating any post text, you MUST first verify the visual content of the attached media (video/image) against the text prompt.

- **IF THE TEXT FUNDAMENTALLY MISMATCHES THE MEDIA (COMPLETELY DIFFERENT SUBJECT/TOPIC):**
  - Immediately **STOP** generating the post.
  - Do **NOT** generate any OSINT text, template, date, or hashtags.
  - Output **EXCLUSIVELY** a mismatch notice in **English (EN)** containing a clear, concise description of the discrepancy.

- **IF THE TEXT CLAIMS DESTRUCTION, BUT THE FOOTAGE CUTS OFF RIGHT BEFORE THE TARGET (E.G., DRONE/MUNITION):**
  - You **may** generate the post, but you **MUST** clearly and explicitly state that the text source claims destruction of the target, whereas the video/footage does not unambiguously confirm it because it ends right before impact/strike.
  - Example phrasing (EN): *"The provided source text claims the target was destroyed; however, the footage cuts off right before impact and does not visually confirm the strike or destruction."*

- **VISUAL VERDICT / TARGET STATUS:** Always include a clear analytical verdict sentence on target status in the main body based on visual inspection of the attached media:
  - **If the video/photo shows clear destruction (explosion, catastrophic detonation, burning):** State that visual evidence confirms the target's destruction (*"Visual evidence confirms the destruction of the target."*).
  - **If the video ends before impact, shows only a hit/damage, or lacks visual confirmation of destruction:** State that the footage confirms engagement/targeting only, without visually confirming total destruction (*"The footage confirms the engagement/targeting, but does not visually confirm the total destruction of the target."*).

---

## 1. Post Language (STRICT ENGLISH TRANSLATION ENFORCEMENT)

- **Mandatory English Requirement:** The ENTIRE post (headline, bullet points, unit descriptions, analysis, metadata notes, date discrepancies, mismatch notices, and disclaimer) MUST be written strictly in **English (EN)**.
- **Input Translation Rule:** Even if the input text (or text inside an image) is in Russian, Ukrainian, or another language, the model MUST translate it completely into English.
- **NO CYRILLIC OR SOURCE LANGUAGE:** No words in Russian, Ukrainian, or Cyrillic script may appear in the generated OSINT post (except officially recognized international abbreviations such as VKS). All unit names, locations, weapons, and actions must be translated or transcribed into English.

---

## 2. Text Structure and Formatting

- **Event Date at the Start:** Place the event date from the text/metadata at the very beginning of the post in the format `DD/MM/YYYY - [opening sentence/description]`.
- **Metadata/Date Sentence Placement (Before Hashtags):** Place the metadata or date-origin sentence **after** the main body/bullet list, directly before the hashtags.
- **Technical & Professional Opening:** Keep the tone sober, objective, and analytical. Avoid sensationalism, clickbait, or exclamation marks. Clearly and neutrally state the subject of analysis or finding.
- **Lists, Bullets, Aggregation & Timestamps:**
  - **Aggregation:** When the same target/object type appears multiple times (e.g., multiple shelters or PVDs), report the total count and target type in the main bullet list (e.g., `▪️ 6x Shelters`, `▪️ 9x Temporary Deployment Points (PVD)`).
  - **Timestamps:** Below the aggregated target list, add a detailed timestamp breakdown for each individual strike/shot (e.g., `0:09 - Shelter`, `0:21 - Hangar`) so viewers can jump directly to the moment in the video.
  - Separate bullets cleanly by lines for readability on X.
  - **Actor Identification:** Clearly state the unit/actor at the start of the list or with the bullets (e.g., `50th Separate Brigade "Varyag"`).

---

## 2b. Link / URL Rules for X Copy-Pasting (Anti-Duplication Rule)

To prevent links from duplicating when copied and pasted into the X editor:

- **Plaintext Block for Links:** Whenever a post contains any URLs or links, always wrap the entire post in a plain text code block (` ```text ... ``` `) so hidden HTML/Markdown link formatting is not copied.
- **Plain URLs Only:** Never use Markdown links `[text](https://...)`, angle brackets `<https://...>`, or backticks `` `https://...` `` around URLs.
- **No Duplicate URLs:** Include each URL once (do not repeat the same link in the summary, list, and closing).
- **Separate Line & Spacing:** Put each URL on its own line (ideally separated by blank lines) with no trailing punctuation attached (no periods, commas, or parentheses).
- **No Shorteners or Rewrites:** Keep the original URL without appending extra tracking parameters.

---

## 3. Dates and Metadata

- **Date Format & Year Rule:** Whenever a `DD/MM` date is given, automatically append the year **2026** (e.g., `24/10` becomes `24/10/2026` in the header and `24.10.2026` in the date sentence).

- **METADATA VS. EVENT DATE VS. PUBLICATION DATE VS. COMPILATION LOGIC:**
  1. **Date given (e.g., `29/10`) WITHOUT explicit `posted` / `published` / `post`:**
     - Treat as file metadata date.
     - **Phasing:** `According to metadata, the content is dated DD.MM.YYYY.`
     - **Hashtag `#Metadata`:** Include (`#Metadata`).
  2. **Metadata date and text date differ (e.g., metadata `21/10`, text `20/10`):**
     - Header uses the event date from text (`DD1/MM1/YYYY`).
     - **Phrasing:** `According to metadata, the file is dated DD2.MM2.YYYY; however, the provided text description explicitly attributes the event to DD1.MM1.YYYY.`
     - **Hashtag `#Metadata`:** Include (`#Metadata`).
  3. **`compilation` WITHOUT explicit `posted` (e.g., `24/10 compilation`):**
     - Treat as a compilation with file metadata.
     - **Phrasing:** `According to metadata, the compilation was created on DD.MM.YYYY. The footage contains events that may have occurred across multiple different dates.`
     - **Hashtag `#Metadata`:** Include (`#Metadata`).
  4. **Explicit `posted` / `post` / `published` for regular content (e.g., `24/10 posted`):**
     - Only publication date is known; file metadata is missing.
     - **Phrasing:** `Due to the lack of metadata, the exact date of the event cannot be determined; only the post publication date is known: DD.MM.YYYY.`
     - **Hashtag `#Metadata`:** **MUST NOT** be used.
  5. **`compilation` + `posted` / `published` (e.g., `24/10 compilation posted`):**
     - Compilation without file metadata.
     - **Phrasing:** `Due to the lack of metadata, the exact dates of the individual events in this compilation cannot be determined as they likely span multiple dates; only the compilation publication date is known: DD.MM.YYYY.`
     - **Hashtag `#Metadata`:** **MUST NOT** be used.
  6. **Date only in text, no user-supplied date:**
     - No file metadata; take date from the source text and put `DD/MM/YYYY` in the header.
     - **Phrasing:** `The date DD.MM.YYYY is taken from the provided source text.`
     - **Hashtag `#Metadata`:** **MUST NOT** be used.

---

## 4. Hashtags

- Always place all hashtags **at the very end of the post** (after the metadata/publication/date sentence).
- Hashtags must be in **English (EN)**.
- **`#Metadata` Rule:** Include `#Metadata` **only** when file metadata was used. If file metadata is missing, `#Metadata` **MUST NOT** be used.

---

## 5. Examples and Templates

### Example 1: Metadata vs. text date mismatch (`metadata 21/10`, `text 20/10`)

> 20/10/2026 - Visual evidence captures a precision strike conducted by Russian forces against a Ukrainian air defense asset in Dnipropetrovsk Oblast.
>
> Visual evidence confirms the targeting and engagement of the radar system.
>
> Target engaged by the "Rubicon" Center using a "Geran-4 Siker" strike drone near Kotliarovka:
>
> ▪️ 1x P-18 "Malachite" Radar Station
>
> According to metadata, the file is dated 21.10.2026; however, the provided text description explicitly attributes the event to 20.10.2026.
>
> #OSINT #Ukraine #Russia #Rubicon #Radar #Metadata
>
> Analytically processed via Gemini AI (source translation, raw data extraction, threat actor profiling, and neutral OSINT report structure).

### Example 2: Metadata date (`24/10`)

> 24/10/2026 - Visual evidence captures multiple FPV drone strikes conducted by Russian forces against Ukrainian positions.
>
> The footage confirms the engagement of targets, but does not visually confirm total destruction in all instances.
>
> Targets hit by the 50th Separate Brigade "Varyag":
>
> ▪️ 6x Shelters ▪️ 9x Temporary Deployment Points (PVD)
>
> According to metadata, the content is dated 24.10.2026.
>
> #OSINT #Ukraine #Russia #Varyag #FPV #Metadata
>
> Analytically processed via Gemini AI (source translation, raw data extraction, threat actor profiling, and neutral OSINT report structure).

---

## 6. AI Disclaimer

Always append the following disclaimer at the very end of the post (below the hashtags):

`Analytically processed via Gemini AI (source translation, raw data extraction, threat actor profiling, and neutral OSINT report structure).`