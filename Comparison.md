# Week 4: XML vs JSON comparison

Team members: ______________________ , ______________________ , ______________________

Open `patients.xml` (Week 3 format) and `patients.json` (this week) side by side. Both files describe the same two fictional patients. Replace each `___` with your answer, then commit with the message `Complete XML vs JSON comparison`.

## 1. Identifiers and status

How does each format store a patient's `id` and `status`?

- XML: `id` and `status` are attributes on each `<patient>` element.
- JSON: `id` and `status` are string properties inside {} brackets.

## 2. Lists

How does each format store Amina Noor's list of allergies?

- XML: Repeated <allergy> elements inside <allergies>.
- JSON: They are an array of strings in the "allergies" property: ["penicillin", "latex"].

## 3. Size

Copy the numbers from the **XML vs JSON size** panel on your live site.

- patients.xml: 912 characters
- patients.json: 1115 characters
- patients.json minified: 595 characters

Why is the indented JSON file larger than the minified version, and which one would a web API usually send?

Indented JSON includes whitespace such as line breaks and spaces. Minifying removes that whitespaces. A web API usually sends minified JSON to reduce the amount of data transmitted.

## 4. Special characters

In Week 3 you had to write `&amp;` for the ampersand in "Sepsis & dehydration". What does JSON need for the same text? Which characters must be escaped inside a JSON string?

JSON can contain the ampersand directly, so the text is "Sepsis & dehydration". Inside a JSON string, double quotes, backslashes, newlines and tabs must be escaped.

## 5. Each student explains one nested value

Write the full path from the top of `patients.json` to one nested value, and the value it returns. Example: `clinic.patients[0].contact.phone` returns `"555-0142"`. Each student picks a different value.

| Student | Path | Value |
| --- | --- | --- |
| Student 1 | `clinic.patients[0].contact.phone` | `"555-0142"` |
| Student 2 | `clinic.patients[0].allergies[1]` | `"latex"` |

## 6. Which format would you choose?

In one or two sentences: when would your team pick JSON, and when would you still pick XML?

Our team would choose JSON for web APIs and JavaScript applications because it maps naturally to objects and arrays and is easiler to read. It's minified version is smaller than XML. We would still choose XML when a system or document standard requires it, or when its schemas and document features are useful.
