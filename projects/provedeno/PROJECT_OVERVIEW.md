# PROVEDENO — project overview

## Problem

Cash expenses, income and transfers in a restaurant are often reported in chat messages and entered into the POS later, or forgotten. The owner cannot see who spent what and whether it was checked.

## Solution

A Telegram bot collects a structured request from the employee, sends it to an approver and, after approval, creates the financial transaction in Poster. Every step is recorded.

## Users

| Role | Can |
|---|---|
| Employee | Register, create requests, see their status |
| Restaurant administrator | Approve, edit or reject requests of others |
| Owner | Everything above, plus manage staff and connect Poster |
| Service operator | Manage which restaurants have access |

## Scope

A multi-tenant hosted service: many restaurants, each with its own staff, group, Poster connection and data.

## My role

Product owner of the project: requirements, rules, checks in Telegram and acceptance. Implementation was done with Claude Code agents; 158 of 164 commits carry an AI co-author line.

## Timeline

Git history runs from 17 November to 20 December 2026.
