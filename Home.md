*Our weekly meeting is on every Thursdays at 9pm within our gitter chat.*

# 11.05.2017
- we have a new merge request open (#54)
    - needs review
- requested changes for #53

---

# 04.05.2017
- Increased test coverage! :)
- HTTP Error handling open (#53)

---

# 13.04.2017
- Nothing to mention

---

# 30.03.2017
- kcov is broken in relation to cargo, coverage upload currently not possible
- created two issues #49, #50

---

# 23.03.2017
# Topics
- #46 closed, we are now using the error chain crate for error handling
- The testcoverage is not triggered for the current master and hangs at your "commented the main function" commit.

---

# 16.03.2017 - Meetup
# Topics
- Markdown crate performance improvement merged, but we are looking forward to our own mapping of an existing library.
- WebServer Integration should be able to edit files (like an internal editor)

---

# 09.03.2017
# Topics
- #36 merged: HTML file creation in output directory 
- #35 merged: Cleanup iron and overall code 
- related issues are closed too
- still no response from the markdown crate owner
- loading plugins could be problematic, we found out that loading .so files is not a good option
    - A first solution would be to insert the plugins within our repo, so they will be compiled together with the lib.

# Todos
- Try to finish more issues before the meetup
- Folder structure of markdown files is not preserved during html generation
- Find a way to solve the markdown crate issue:
    1. Forking it and using our fork
    2. Creating bindings to another lib (maybe the most economic solution)
    3. Creating it fully by our own

---

# 02.03.2017
# Topics
- still no response from the markdown crate owner
- #35 (iron code cleanup) waiting for review and merge

# Todos
- Look forward for open issues and pull requests

---

# 23.02.2017
# Topics
- #8 closed, #6 resolved
- test coverage increased (#18 resolved)
- markdown crate slow (#26)

# Todos
- iron integration needs review (#33) and spawns new upcoming issues
- we wait a bit more for the markdown.rs pull request

---

# 09.02.2017
# Topics
- #9 and #21 closed (we have now a sane error handling)
- had a short look at rocket.rs framework. It is cool, but needs a nightly compiler
- next week is a meetup @ the basislager :)

# Todos
- look forward to #8/#6
- increase test coverage (#18)

---

# 02.02.2017

## Topics
- #4 and #12 are closed, so we are pretty happy to continue our work here
- #8 and #6 are a bit delayed, but we will continue the work
- #11 closed, for further contribution we have #19 now (http server integration)

## Todos
- #18 and #9 (error handling and test coverage)
- #19 as a first test implementation
- #6 and #8 continued

---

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

## Todos
- Add sane error handling (get rid of `.unwrap(), .expect(...)`, add explaining error messages) #9
- Replace the current CLI parsing with clap #4
- Investigate possible web server integration #11
- Make internal structure modular #12