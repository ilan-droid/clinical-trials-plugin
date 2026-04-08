# Clinical Trials Plugin for Claude

A Claude plugin that helps patients and caregivers find, understand, and assess clinical trials from [ClinicalTrials.gov](https://clinicaltrials.gov).

## What it does

When installed, this plugin gives Claude a `clinical-trials` skill that:

- Searches for recruiting trials by condition, location, and demographics
- Checks eligibility based on age, sex, keywords, and location
- Finds trials near a specific city or zip code
- Looks up full details for a specific trial by NCT ID
- Presents everything in plain, patient-friendly language (no unexplained jargon)
- Always includes a medical disclaimer

Works best when the [ClinicalTrials MCP server](https://github.com/ilan-droid/ClinicalTrialsMCP) is connected, but guides the conversation even without it.

## Install

### Via Claude Code

```bash
/plugin marketplace add ilan-droid/clinical-trials-plugin
/plugin install clinical-trials@clinical-trials-marketplace
```

### Via Cowork (org admins)

Upload the plugin ZIP file in **Organization settings → Plugins → Add plugins → Upload a file**.

## Usage

Once installed, Claude will automatically use the skill whenever someone asks about clinical trials, experimental treatments, or research studies for a medical condition. Example prompts:

- *"My mom has stage 3 ovarian cancer. Are there any trials she could look into near Boston?"*
- *"I'm 52, male, with type 2 diabetes. Are there any trials in Chicago I could join?"*
- *"What is NCT05150366?"*

## Requirements

- Claude Code or Cowork with Skills enabled
- Optional: [ClinicalTrials MCP server](https://github.com/ilan-droid/ClinicalTrialsMCP) for live trial data

## License

MIT
