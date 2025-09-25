# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a hackathon project for Brew & Bean Coffee Co., a coffee shop chain looking to modernize their operations. The challenge focuses on improving customer experience through digital solutions.

## Business Context

Brew & Bean Coffee Co. is a 5-location coffee chain facing:
- 15% revenue decline over 18 months
- Customer complaints about wait times (average 8 minutes during peak)
- 67% of customers report wait times are too long
- 38% want mobile ordering capability
- Competitive pressure from modernized competitors with apps

## Challenge Focus

The primary challenge is **Customer Experience Revolution** targeting users like Sarah Chen (28, Marketing Professional) who:
- Grabs coffee 4x/week before 9am meetings
- Currently waits 10+ minutes
- Wants to skip lines and earn rewards effortlessly
- Success metrics: Reduce wait time to <3 minutes, increase loyalty engagement by 40%

## Repository Structure

This appears to be a new hackathon project with minimal initial setup:
- Contains only a README.md with the project brief
- No existing codebase, dependencies, or build configuration
- Ready for initial development setup

## Development Workflow

**MANDATORY**: All development agents MUST follow this consistent workflow:

1. **Branch Management**: Always create a new feature branch before making changes
   - Use descriptive branch names (e.g., `feature/mobile-ordering`, `fix/auth-bug`)
   - Never commit directly to main/master branch

2. **Commit Strategy**: Make small, focused commits with clear messages
   - Commit early and often with meaningful changes
   - Use conventional commit format: `type: description`
   - Examples: `feat: add mobile order component`, `fix: resolve auth timeout`

3. **Pull Request Process**: When feature is complete, open a proper PR
   - Include clear description of changes and testing performed
   - Reference any related issues or requirements
   - Wait for review before merging

## Development Notes

Since this is a fresh hackathon project, any technology stack and architecture decisions will need to be made based on the challenge requirements. Consider:
- Mobile-first approach given the 38% demand for mobile ordering
- Integration with existing POS systems for seamless operations
- Real-time order tracking to reduce perceived wait times
- Loyalty program integration for the 45% frustrated with current program

## Agent-Specific Instructions

### Angular Coffee App Developer Agent
- MUST follow the Development Workflow above for all code changes
- Focus on mobile-first responsive design for coffee shop ordering
- Implement fast, intuitive user interfaces optimized for quick transactions
- Consider offline capabilities and real-time order status updates

### UX Product Owner Agent
- MUST follow the Development Workflow above when creating any code artifacts
- Focus on Sarah Chen persona and <3 minute wait time goal
- Prioritize user flows that reduce friction in ordering process
- Document user stories and acceptance criteria in PR descriptions

### Mobile QA Specialist Agent
- MUST follow the Development Workflow above for test implementations
- Focus on performance testing for peak hour traffic simulation
- Test mobile ordering flows under various network conditions
- Validate loyalty program integration and payment processing
