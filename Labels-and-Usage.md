
## Proposed label structure

<Issue Type>-<Priority>-<PR Type>

* question - either a question that as a
* bug
* enhancement

### Process Related

- Strategic - a change that significantly would change scope/meaning/technology of project. Shall be discussed in VSS project meetings. If meeting is in favor of the idea the Data Expert Group shall be involved - they may in turn consult or escalate to board, or decide that the change must be discussed at an AMM. Only after approval by Data Expert Group the change may be merged. From this point handled as a major change, but timeplan for release must be clearly communicated
- Major - a change that either significantly adds new functionality, or affects backward compatibility. May only be released as part of major release. A maintainer shall acknowledge the reception of the PR in a comment and ask for comments. If no-one objects within 2 weeks the PR can be merged by a maintainer. The PR shall be announced in VSS meetings and on other channels like Slack. If there are objections there shall be a formal vote. 
- Minor - A change that is not major and not trivial. A maintainer shall acknowledge the reception of the PR in a comment and ask for comments. If no-one objects within 2 weeks the PR can be merged by a maintainer. No need for the PR to be announced or mentioned in VSS meetings unless there are objections.
- Trivial - Spelling fixes, submodule update, trivial bug-fixes, critical bug-fixes and similar. A maintainer may merge the change directly if the maintainer does not have any objections and CI pass without problems. The maintainer may ask someone else to review or test the change, but it is not mandatory. 
- Wontfix - used, possibly in combination with one of the others if a maintainer suggests that the enhancement proposal shall be closed or the pull request close ddue to that 

## Old labels

![image](https://user-images.githubusercontent.com/30996601/206708003-d781cc13-d664-40e5-abb0-cffa5c624e12.png)
