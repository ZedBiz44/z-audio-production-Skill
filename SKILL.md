---
name: z-audio-production
description: Use for approved narration and production audio packages.
---

# Z Audio Production

Produce an approved, reusable audio package without taking over the visual production job. Treat the approved dry master as the timing and performance source for every downstream consumer.

## 1. Establish The Job (Select Lane)

Confirm the project, script, voice route, deadline, and cost ceiling. Choose the appropriate production lane:

**Rapid Execution Lane** (For quick social media, temporary proofs, or internal TTS)
- Use an approved stock voice (e.g., Grok, OpenAI TTS).
- Bypass the formal audition matrix.
- Generate native provider files (no mandatory 48 kHz WAV or JSON manifest unless requested).

**Brand Voice / Client Lane** (For recurring brand identities, voice clones, or video handoffs)
- Require a Voice Identity Package and explicit consent.
- Run a controlled same-script audition if the voice is new.
- Use the [Brand Voice Package Template](assets/brand-voice-package-template.md) for the human-to-agent handoff.
- Deliver a 48 kHz PCM WAV dry master and a completed JSON audio manifest.

## 2. Enforce Rights And Identity Controls

- **Consent:** Require recorded permission before cloning or imitating a real person. Possession of a recording is not consent.
- **Identity:** Keep source recordings, consent references, and provider settings in a Voice Identity Package.
- **Portability:** Do not claim a provider voice ID is portable. Preserve original sources to recreate the voice elsewhere.

## 3. Verify The Production Route

- Confirm the tool/API is callable. Documented capability ≠ live route.
- Estimate the whole assignment before paid work. Stop if it exceeds the user budget or the organization limit. For ZedBiz work, the default is **$2.00 cumulative only when Get-er-Done authority applies**; follow the [ZedBiz implementation profile](references/implementation-profile.md).
- Do not silently change provider, model, voice, or language.
- *Avatar Routing:* For a disposable proof or approved non-brand rapid job, provider-native avatar audio may be used when it is the simplest reliable route and a usable dry master is retained. For recurring voices, approved brand identities, or lip-sync-critical work, keep an independent approved dry master and give the avatar tool exact extracts from that master.

## 4. Produce The Approved Dry Master

- **Listen:** Script-in means script-out. Listen to the whole file. Do not report done without a real playable file you heard.
- **Deliver:** Download and attach the requested audio file. A provider URL, job ID, or “still generating” message is not the deliverable.
- **Dry:** Keep narration dry (no music/effects).
- **Integrity:** Never invent job IDs or "it rendered."
- **Versioning:** Never overwrite an approved master. Version it.
- **Performance:** Direct meaningful pace, emphasis, pause, emotion, and energy changes. “Clean and polished” is not enough when the character is supposed to feel human.
- **Targeted takes:** When a line is flat or difficult, generate or record a short alternate take for that passage. Assemble the chosen passages into one continuous approved master; do not hand video production several unrelated scene performances.

## 5. Store The Production Package

- Audio made for a video stays with the video assignment in Z1VC-Video-Creation-Files (Z-Operations shared drive). The z-files-folders skill picks the destination, folder names and file names. This skill only decides which files to save and when. Hand it: the owner, the video assignment folder, each file's purpose (source, working, review, approved or record), and the voice used.
- Do not save the only retained copy in a personal My Drive, a provider account, a chat thread or a temporary VPS folder. Do not create a new top-level creation area for audio.
- What to save and when:
  - Before video assembly: the approved dry master and exact scene extracts (working material, under Working-Files/Audio in the video assignment).
  - Useful source or pronunciation references (source material).
  - Reusable character voices: the approved voice package under the owner's shared-assets folder in Z1VC, for example Z1VC-Core-Ventures-Video-Creation/ZCLV-LightningIM-Video/ZCLV-Shared-Assets/<Voice-Name>-Brand-Voice/. The voice folder can hold the approved package, reference recordings, settings, sample scripts and provider references.
  - Production records, meaning the manifest, job reference, cost, settings, filenames, hashes, approval status and links (record material, in the assignment's Assignment-Records).
- Consent, licensing and financial originals stay with the business records; link them from the voice package.
- Standalone audio that is not part of a video (a podcast, a training recording, a client audio deliverable) is filed by its business purpose with that work through z-files-folders, not in Z1VC.
- Local agent or VPS storage is temporary working space. After listening and technical checks, save retained files through z-files-folders and verify them there before reporting completion.
- Stop if the owner, permissions or destination are unclear.

## 6. Create Derivatives From The Master

- The approved dry master is the timing and performance source.
- Do not regenerate the same line for a new pose or scene.
- Video owns visuals. Audio does not make avatars, B-roll, captions, or final video.

## 7. Failure And Stop Conditions

- One transient retry after checking real job status.
- Two paid failures on the same unit → stop.
- Stop when consent, ownership, or budget is unresolved.
- Follow the [security and rollback review](references/security-review.md) for data privacy, credentials, and rollback procedures.

## References (Load as needed based on Lane)
- [Provider Selection & Auditions](references/provider-selection.md) (Brand Voice)
- [Audio Workflows](references/audio-workflows.md) (Brand Voice)
- [Quality Gates](references/quality-gates.md) (Brand Voice)
- [Audio-To-Video Handoff](references/video-handoff.md) (Video Handoff)
- [Audio Manifest Template](assets/audio-manifest-template.json) (Brand Voice / Handoff)
- [Production Brief Template](assets/audio-production-brief-template.md) (Brand Voice)
- [Brand Voice Package Template](assets/brand-voice-package-template.md) (New or changed recurring voice)


