# https://www.conventionalcommits.org/en/v1.0.0/
# https://github.com/commitizen/conventional-commit-types

# Semantic Versioning: MAJOR.MINOR.PATCH
# - MAJOR: incompatible API changes (breaking)
# - MINOR: backwards-compatible functionality (feat)
# - PATCH: backwards-compatible bug fixes (fix, perf, etc.)

# Primary Types
feat: Features (A new feature)
fix: Bug Fixes (A bug fix)
docs: Documentation (Documentation only changes)
style: Styles (Changes that do not affect the meaning of the code)
refactor: Code Refactoring (A code change that neither fixes a bug nor adds a feature)
perf: Performance Improvements (A code change that improves performance)
test: Tests (Adding missing tests or correcting existing tests)
build: Builds (Changes that affect the build system or external dependencies)
ci: CI (Changes to our CI configuration files and scripts)
chore: Chores (Other changes that don't modify src or test files)
revert: Reverts (Reverts a previous commit)

# Scopes (optional)
# agent-claim-extractor: Claim Extractor Agent
# agent-claim-verifier: Claim Verifier Agent
# agent-fact-checker: Fact Checker Agent
# web: Frontend (Next.js)
# api: API endpoints
# db: Database
# deps: Dependencies
# docs: Documentation
# config: Configuration files

# Examples:
# feat(claim-extractor): add Spanish language support
# fix(claim-verifier): resolve infinite loop in search decision
# docs: update CONTRIBUTING.md with clearer guidelines
# perf(api): optimize database queries for faster response times
# refactor(web): simplify component state management
# test(agent): add unit tests for validation node
# ci: add automated deployment workflow
# build: update Python version to 3.12
# chore: clean up unused imports
# revert: revert "feat: change API response format"
