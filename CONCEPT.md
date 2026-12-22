# Concept

## Purpose

A decision that binds several repositories needs one place where a person or an agent finds it. This repository is that place for the organization ostendorf-cloud.

## Users

The owner of the organization, and the people and agents who work on its repositories.

## What it does

- Takes decision records that bind several repositories, one file per decision in `decisions/`.
- Keeps every record public.

## What it does not do

- No large collection. The owner wants few records, so that their number does not explode.
- No conventions. A convention that repositories follow is a rule in a skill.
- No decisions of a single repository. They live in `decisions/` of that repository.
- No record of what the code, a linter config or a `CONCEPT.md` settles. It is written down there already.

## Basics

- A record is the exception. Most decisions need none.
- A decision has one place.
- A new record supersedes an old one. No record is deleted or renumbered.
- The skill `decisions` holds the rules for a record. This repository does not repeat them.
