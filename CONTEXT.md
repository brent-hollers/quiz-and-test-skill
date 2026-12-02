# Assessment Builder

Skills that let teachers build error-free quizzes and tests from source material, and validate them before they reach students.

## Language

### The assessment

**Assessment**:
A set of Items built for one class, from one Assessment Spec. "Quiz" and "test" are just labels for its length or stakes.
_Avoid_: Quiz, test, exam (as the umbrella term)

**Item**:
One question in an Assessment, together with its answer choices, correct answer, and the Concept it tests.
_Avoid_: Question (when the choices and key are meant too)

**Item Type**:
The form of an Item. Version 1 has five: multiple choice, multiple select, true/false, matching, and short answer.
_Avoid_: Question format

**Answer Key**:
The correct answer for every Item in an Assessment, with a short reason and a Source Material citation for each.

**Student Copy**:
The version of an Assessment given to students, with no answers in it. It is always delivered separately from the Answer Key.
_Avoid_: Student version, handout

**Answer Position Plan**:
The letter of the correct choice for each Item, decided before the Items are written so correct answers are spread evenly and unpredictably.
_Avoid_: Shuffle, randomization (as the name for this)

**Fixed-Order Choices**:
Answer choices that keep their natural order instead of following the Answer Position Plan: numbers ascending, dates chronological, and True before False.

### What it must meet

**Assessment Spec**:
What a teacher asks for in one Assessment: topic, grade level, Item count and mix, standards, difficulty, Source Material, output format, and any extra rules for this Assessment only.
_Avoid_: Requirements, settings, prompt

**Quality Rules**:
The fixed rules every Assessment must pass, whatever the Assessment Spec says. Teachers can add rules on top but cannot turn these off.
_Avoid_: Requirements, guidelines, standards (standards means curriculum standards)

### Sources

**Source Material**:
The approved content every Item must trace back to: an uploaded file, a web page, or a source text built from a teacher's written concepts.
_Avoid_: Context, input, reference

**Concept**:
An idea, skill, or fact the Source Material teaches, such as "static methods belong to the class, not an instance." Items test Concepts and may use new scenarios, numbers, or code that the Source Material never shows, rather than repeating its wording.
_Avoid_: Topic, fact (as the unit an Item tests)

**Assumed Knowledge**:
Earlier skills a teacher says students already have, listed in the Assessment Spec. If none are listed, it means ordinary earlier-grade basics. An Item may only require Concepts and Assumed Knowledge.
_Avoid_: Prerequisites, prior knowledge

**Written Concepts**:
Topics a teacher types in without supplying a document. These are turned into a source text, and the teacher approves it before it counts as Source Material.

**Source Summary**:
The skill's report, before any Items are written, of what it read from each source, what it could not read, and the Concepts it found. The teacher confirms it, and can adjust the Concepts, before building continues.

**Inaccessible Source**:
Material a teacher supplies that the model cannot fully read, such as a page behind a login, a broken link, or an image-only scan. The teacher must always be told about it, and it never counts as Source Material.

### Validation

**Validation**:
The check, after Items are built, of whether an Assessment meets its Assessment Spec and the Quality Rules and is ready to deliver.

**Student Simulation**:
Part of Validation: answering the Assessment as a student at the target grade, without seeing the Answer Key. It runs as a strong student (to check the Answer Key) and as a typical student (to check clarity).
_Avoid_: Test run, dry run

**Independent Validation**:
Validation run in a new chat that sees only the Student Copy, the Assessment Spec, and the Source Material, and checks against the Answer Key only at the end. Used for high-stakes tests and for quizzes teachers wrote themselves.

**Validation Report**:
What Validation produces for the teacher: which checks passed, each problem as a Blocker or a Warning, and a final verdict of Ready to deliver or Not ready.

**Blocker**:
A Validation problem serious enough to trigger revision and block a Ready to deliver verdict, such as an Answer Key disagreement or an Item that needs knowledge outside the Concepts and Assumed Knowledge.

**Warning**:
A Validation problem listed in the Validation Report that doesn't trigger revision, such as a weak distractor or a slightly high reading level.
