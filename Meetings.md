# 26.01.2017
## Topics
- #4 closed (Clap integration)
- #12 closed (Modularity)

Since gitter was offline a regular meeting was not possible.

---
# 19.01.2017
## Topics
- Current code + review.
- Which github workflow to use?
- Next steps

## Decisions
- Using a basic fork and pull request for further contributions
    - Preferred merge action: squash commits
- Merging commits can be done by everyone but not the contributor, which means we have a code review by another participant

## Todo until next meeting
- Add sane error handling (get rid of `.unwrap(), .expect(...)`, add explaining error messages) #9
- Replace the current CLI parsing with clap #4
- Investigate possible web server integration #11
- Make internal structure modular #12