# visual-appeal-ranker-depth0

An [ObjectiveAI](https://github.com/ObjectiveAI) vector function that compares and ranks dating profiles by visual appeal using ensemble LLM voting.

## Overview

Given a set of dating profiles -- each containing photos, a bio, and optional metadata -- this function produces a **ranking vector**: an array of scores (one per profile, summing to ~1) where higher scores indicate more visually appealing profiles. It evaluates *presentation quality*, not physical attractiveness or personal worth.

This is a **depth-0 vector function**, meaning it uses `vector.completion` tasks directly rather than composing sub-functions. An ensemble of LLMs examines the profiles, votes on which is most appealing across multiple evaluation dimensions, and those votes are aggregated into the final ranking.

## Input Schema

```jsonc
{
  "profiles": [
    {
      // Required
      "profile_pictures": [/* array of images, at least 1 */],
      "bio": "User-written bio text",

      // Optional
      "name": "Display name",
      "age": 28,                           // integer, 18-120
      "occupation": "Job title",
      "interests": ["hiking", "cooking"]   // array of strings
    }
    // ... at least 2 profiles required
  ]
}
```

### Field Details

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `profile_pictures` | `image[]` | Yes | Photos the user has chosen for their profile. At least 1 required. |
| `bio` | `string` | Yes | Self-authored text accompanying the profile. |
| `name` | `string` | No | Display name. Provides context but does not directly affect ranking. |
| `age` | `integer` | No | Age in years (18-120). Contextualizes presentation expectations. |
| `occupation` | `string` | No | Profession or job title. |
| `interests` | `string[]` | No | Listed hobbies or interests. |

## Output

A vector of floats with length equal to the number of input profiles. Scores sum to approximately 1. Higher scores indicate more visually appealing profiles relative to the others in the set.

**Example:** For 3 profiles where the second is strongest:
```json
[0.25, 0.50, 0.25]
```

## Evaluation Tasks

The function uses 6 `vector.completion` tasks, each evaluating a different dimension of visual appeal. The final output is a weighted average of all task scores, with weights learned by the profile.

| # | Task | What It Measures |
|---|------|------------------|
| 1 | **Photo Aesthetic Quality** | Composition, lighting, color/tone, resolution, backgrounds |
| 2 | **Grooming & Presentation** | Personal grooming, hygiene signals, posture, consistency across photos |
| 3 | **Style & Fashion** | Clothing fit, outfit cohesion, context-appropriateness, personal aesthetic |
| 4 | **Collection Variety** | Activity/setting/angle diversity, social context, collection completeness |
| 5 | **Authenticity & Naturalness** | Genuine expression, natural posing, cliche avoidance, editing honesty |
| 6 | **Overall Visual Appeal** | Holistic first impression, photo-bio congruence, gestalt quality |

Tasks 1-5 correspond to the five evaluation criteria in the specification. Task 6 is a holistic assessment that captures emergent quality beyond the sum of individual dimensions.

### Expected Weight Hierarchy

The profile training process learns how much each task matters. The expected hierarchy:

1. **Authenticity** (highest) -- the multiplier that makes everything else believable
2. **Overall Appeal** (high) -- captures the gestalt; natural tiebreaker
3. **Photo Aesthetics** (medium-high) -- technical quality is immediately visible
4. **Grooming** (medium) -- effort signal; necessary but not sufficient
5. **Collection Variety** (medium-low) -- breadth of evidence
6. **Style/Fashion** (lower) -- expressive layer; distinguishes good from great

## Repository Structure

```
visual-appeal-ranker/
  function/                  # Function definition (source of truth)
    type.json                #   "vector.function"
    description.json         #   Human-readable description
    input_schema.json        #   JSON Schema for input validation
    output_length.json       #   Starlark: len(input['profiles'])
    input_split.json         #   Starlark: split input for SwissSystem strategy
    input_merge.json         #   Starlark: merge split inputs back
    input_maps.json          #   null (not used)
    tasks.json               #   6 vector.completion task definitions
  github/
    description.json         #   GitHub repo description
  examples/                  #   Example function-profile pairs (if any)
  plans/
    1.md                     #   Implementation plan
  inputs.json                #   12 test inputs with compiled tasks
  function.json              #   Built function artifact (generated)
  profile.json               #   Built profile artifact (generated)
  compiledTasks.json         #   Compiled task cache (generated)
  build.ts                   #   Builds function.json + profile.json, runs tests
  commitAndPush.ts           #   Commits and pushes changes
  SPEC.md                    #   Original function specification
  ESSAY.md                   #   In-depth design philosophy
  ESSAY_TASKS.md             #   Detailed task descriptions and rationale
  OBJECTIVEAI_INDEX.md       #   ObjectiveAI platform reference
```

## How It Works

### Starlark Expressions

The function uses [Starlark](https://github.com/bazelbuild/starlark) expressions (a Python-like language) to dynamically construct task content from inputs:

- **`output_length`**: `len(input['profiles'])` -- output vector length matches the number of profiles
- **`input_split`**: Splits multi-profile input into single-profile inputs for the SwissSystem execution strategy
- **`input_merge`**: Reassembles split inputs back into a single multi-profile input
- **Task content**: Each task dynamically builds multimodal prompts containing text descriptions and image references for all profiles in the input

### Execution Strategies

The function supports two execution strategies:

- **Default**: All profiles are compared simultaneously in each task. Every LLM in the ensemble sees all profiles and votes.
- **SwissSystem**: Profiles are split into individual inputs and compared in tournament-style pairwise matchups, then merged. More efficient for large profile sets.

### Ensemble Voting

Each task presents profiles as response options to an ensemble of LLMs. The LLMs produce logprobs-based probability distributions over the responses (profiles), which are aggregated into score vectors. Multiple diverse models reduce individual model bias, which is especially important for the inherently subjective domain of visual appeal assessment.

## Building and Testing

### Prerequisites

- Node.js and npm
- Rust toolchain (for the ObjectiveAI API server)

### Build

```bash
npx ts-node build.ts
```

This command:
1. Reads the `function/` definition files and compiles them into `function.json`
2. Generates a default profile (`profile.json`) with a 5-LLM ensemble
3. Spawns a local Rust API server
4. Runs the full test suite (10 tests)

### Test Suite

| Test | What It Validates |
|------|-------------------|
| Function Schema Validation | `function.json` conforms to the ObjectiveAI function schema |
| Profile Schema Validation | `profile.json` conforms to the profile schema |
| Task Type Validation | All tasks match the function type (`vector.completion` for vector functions) |
| Example Inputs Schema Validation | All inputs in `inputs.json` match the declared input schema |
| Example Inputs Length Validation | Each input's `outputLength` matches the evaluated `output_length` expression |
| Example Inputs Validation | Input values are valid against the schema |
| Compiled Task Validation | Compiled tasks in `inputs.json` match the build system's compilation output |
| Vector Function Validation | `output_length`, `input_split`, and `input_merge` expressions evaluate correctly |
| Vector Function Execution (Default) | End-to-end execution with default strategy produces valid output |
| Vector Function Execution (SwissSystem) | End-to-end execution with SwissSystem strategy produces valid output |

### Commit and Push

```bash
npx ts-node commitAndPush.ts "Your commit message"
```

## Test Inputs

The repository includes 12 diverse test inputs (`inputs.json`) covering a range of edge cases:

- **Profile counts**: 2 to 6 profiles per input
- **Field completeness**: Full metadata, minimal (bio + photo only), mixed
- **Bio variety**: Single-word bios, long multi-sentence bios, generic, specific
- **Photo counts**: 1 to 5 photos per profile
- **Age range**: 19 to 68
- **Special cases**: Empty interests arrays, missing optional fields, asymmetric profiles (one detailed, one minimal)

## Design Philosophy

This function measures **presentation quality**, not attractiveness. Key principles:

- **Body-type neutral**: Two people of vastly different body types can both score highly if they present themselves well
- **Demographically fair**: Age, race, gender expression, and disability should not systematically affect scores
- **Style-agnostic**: Punk, preppy, minimalist, and eclectic aesthetics can all score equally well if executed with intentionality
- **Authenticity-first**: A technically imperfect photo capturing a genuine moment outranks a technically perfect but staged one

See [ESSAY.md](ESSAY.md) for the full design philosophy and [ESSAY_TASKS.md](ESSAY_TASKS.md) for detailed task rationale.

## License

See the repository license for terms.
