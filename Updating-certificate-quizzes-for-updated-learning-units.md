See [#720](https://github.com/Peace-Research-Institute-Frankfurt/websites/issues/720)

## Problem

We're updating many of our learning units. In addition to the unit content (which lives on Github) we also need to update the questions in our certificate section (on Moodle) to match the new content.

We don't want to be in a situation were quiz questions and course content don't match. Ideally we would update content and questions in one atomic transaction, but we'll struggle to do that because they live on totally separate systems. Therefore we need a procedure to prepare the updates for each one and then break over with minimal delay.

We also need to get our authors to write all the questions.

## Background

- We have a single course called "Certificate Section".
- The certificate section contains a series of quiz modules (`mod_quiz`). Existing quizzes cannot be changed because people have already attempted them.
- Each quiz contains 10 questions of various types (Cloze, Matching, Multiple choice, True/False)
- These questions are randomly chosen from a global "Question Bank". Questions in the question bank are assigned to arbitrary categories (we have one for each learning unit). Each quiz module uses one of those categories to pull its 10 "Random questions based on filter condition".
- There are two certificate modules in the course (`mod_customcert`). We use Moodle's standard access restriction feature to block access to these modules until the student has completed each preceeding quiz module.
- The certificate module doesn't know anything about the quizzes, we just manually type the title of each unit into the PDF template.
- We also have a series of courses called "Learning units". These have no content, we just use the metadata (titles, images, custom fields, order) to populate the front page.

## Proposed workflow

1. Deploy new learning unit content (preferably to a subdomain). Don't overwrite existing Lernbar content
2. Update the moodle template
  2.1. Update the [course renderer](https://github.com/Peace-Research-Institute-Frankfurt/elearning-moodle/blob/main/renderers/course_renderer.php#L80) to construct the URL using a parameter called `link_prefix`, which needs to come from a custom field in the Moodle admin.
  2.2. Update the [front page template](https://github.com/Peace-Research-Institute-Frankfurt/elearning-moodle/blob/main/templates/home.mustache#L87) so it only renders contributors where `has_courses` is `true`.
  2.3. Deploy the updated Moodle template
3. For each new/updated learning unit:
  3.1. If the new unit is based on an existing one, [export the existing questions](https://docs.moodle.org/402/en/Export_questions) in the matching category from the question bank ([GIFT format](https://docs.moodle.org/402/en/GIFT_format) seems usable enough), send them to the authors and get notes. Otherwise, have the authors supply questions in plain text format.
  3.2. Create new quiz module and hide it from students
  3.3. Create new question bank category (ie. "LU 01 Update")
  3.4. Create new questions inside that category based on author notes
  3.5. Add 10 random questions based on filter condition to the quiz module, using the new question bank category.
4. For each certificate module
  4.1. Duplicate it and hide it from students
  4.2. Update the access restriction settings to use the newly-created quiz modules from 1.1
  4.3. Update the PDF template to reflect any changes in unit titles or other data
5. Add any new contributors through [Site administration -> Appearance -> Contributors](https://nonproliferation-elearning.eu/admin/settings.php?section=theme_hsfk_slideshow). They won't appear on the front page yet due to 2.2.
5. Breakover (time-sensitive)
  5.1. For each new/updated learning unit:
    5.1.1. Hide the old quiz, show the new one
    5.1.2. Update `link_prefix` custom field (see 2) to point to the new content
    5.1.3. Update `LU Authors` custom field (Settings -> Other fields) to reflect any authorship changes
  5.2. For each certificate module
    5.2.1. Hide the old certificate module, show the new one
