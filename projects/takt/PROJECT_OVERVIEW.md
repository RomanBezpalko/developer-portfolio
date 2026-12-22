# TAKT — project overview

## Problem

A restaurant manager needs a monthly sales target, a realistic split of that target across days, and a way to see during the month whether the venue is on track. Doing this in spreadsheets means copying numbers from the POS by hand.

## Solution

A web application that opens inside the Poster POS admin panel. It reads daily sales from Poster, stores goals and plans in its own database and shows plan against fact per venue.

## Users

Owners and managers who have the «Reports» and «Finance» rights in Poster. Each Poster account is isolated from the others; a chain also sees a total.

## Scope today

The plan–fact module is built: monthly goals, distribution by day, sales dashboard and growth metrics. Other modules shown in the menu (P&L, stock, labels, display) are placeholders marked "coming soon" and are not built.

## My role

Product owner of the project: requirements, business rules, design decisions (recorded in the repository as owner decisions) and acceptance. Implementation was done with Claude Code agents; 182 of 193 commits carry an AI co-author line.

## Timeline

Git history runs from 6 November to 21 December 2026.
