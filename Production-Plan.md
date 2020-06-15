# Index
* [**Production Plan**](https://github.com/x-mat-studio/Project-2/wiki/Production-Plan)<br>
    * [Calendar](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan#general-calendar-of-work) <br>
    * [Contingency List](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan#contingency-list) <br>
    * [Gantt Chart](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan#gantt-chart) <br>
    * [Calendar](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan#general-calendar-of-work) <br>
    * [Sprints](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan#sprints-postmortems-meetings-summaries) <br>
    * [Work Logs](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan#work-logs) <br>
    * [Final team feedback](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan#final-team-feedback) <br>
    * [Used Tools](https://github.com/x-mat-studio/HeartsOfGreed/wiki/Production-Plan#used-tools) <br>

# General Calendar of Work

Considering every sprint to be of approximately two weeks, every task that has been deemed necessary to consider has been included and accounted for. The criteria has been to consider every building block of the project, divide it into smaller pieces, and distribute them accordingly throughout the available timeline (from late February to June 1st), considering:
<ul>
  <li>How much urgency the task had: the more quintessential it was to avoid bottlenecks and to propitiate a fluid work envionment, the earlier it had to be performed.</li>
  <li>The workload of every department: it was highly unrecommended to saturate a specific department (art, design, programming...) during one week, and having them without any work to take care of later. Note that this comes with the reality check that is this project being done by a small group of people, where everyone works on everything, and the natural progression of videogames development, which means that production and design will be followed by art and sound, which will be followed by programming and QA. Nonetheless, this factor has been considered.</li>
  <li>The workload of every sprint: through the estimate of each task's time, calculations have been done to check which sprints would be the most charged with work, and therefore, minor tasks have been moved away from those to avoid saturating the team.</li>
</ul>

<table style="width:100%">
  <tr>
    <th>VERTICAL SLICE</th>
    <th>DATES</th>
    <th>MAIN FEATURE</th>
    <th>VERSION</th>
  </tr>
  <tr>
    <td>Sprint 1</td>
    <td>24-2 : 8-3</td>
    <td>Game Design</td>
    <td>v0.0.1.0</td>
  </tr>
  <tr>
    <td>Sprint 2</td>
    <td>9-3 : 22-3</td>
    <td>Entities' state machine</td>
    <td>v0.1.0.0</td>
  </tr>
  <tr>
    <td>Sprint 3</td>
    <td>23-3 : 5-4</td>
    <td>IA movement and patterns</td>
    <td>v0.4.0.0</td>
  </tr>
  <tr>
    <td>Sprint 4</td>
    <td>6-4 : 19-4</td>
    <td>Minimap, fog of war and UI</td>
    <td>v0.5.0.0</td>
  </tr>
  <tr>
    <td>Sprint 5</td>
    <td>20-4 : 22-4</td>
    <td>Game testing</td>
    <td>v0.6.0.0</td>
  </tr>
  <tr>
    <th>ALPHA</th>
  </tr>
  <tr>
    <td>Sprint 6</td>
    <td>23-4 : 3-5</td>
    <td>Entities specific abilities</td>
    <td>v0.6.1.0</td>
  </tr>
  <tr>
    <td>Sprint 7</td>
    <td>4-5 : 18-5</td>
    <td>Enemy hords adjustment (fun and difficulty calibration)</td>
    <td>v0.9.0.0</td>
  </tr>
  <tr>
    <th>GOLD</th>
  </tr>
  <tr>
    <td>Sprint 8</td>
    <td>19-5 : 1-6</td>
    <td>Final testings and refines</td>
    <td>v0.9.5.0</td>
  </tr>
  <tr>
    <th>FINAL VERSION</th>
    <td></td>
    <td></td>
    <th>v1.0.0.0</th>
  </tr>
</table>

For a more detailed list of the tasks to do, we recommend checking the sketch through which the planning documentation was put together (note that this document won't be updated, since the team is working using hacknplan for a better management; however, it's a great way to see what was taken into consideration at the start of the project and what may have been missed. Also note that even though times were estimated at this stage, those are not the same ones through which final time calculations are done: they were just orientative to tell how to distribute work at every sprint): [Time calculations PDF](https://github.com/x-mat-studio/Project-2/blob/Wiki/Production%20Plan/Time%20calculations.pdf).

# Contingency list

Within the understanding of group work and the realities of programming, we thought convenient to do a contingency list so that if any of this issues were to happen, we would have a general guideline on how to act upon it, and how it would affect the group's performance.

<table style="width:100%">
  <tr>
    <th>CONFLICT</th>
    <th>SOLVING PERIOD</th>
    <th>WORKING DECREASE</th>
    <th>CONTINGENCIES</th>
    <th>HOW TO PROCEDE</th>
  </tr>
  <tr>
    <td>One member stops working</td>
    <td>1 month</td>
    <td>Mid-level</td>
    <td>Task management already considers this option</td>
    <td>Check on member and consult how to react with team leader</td>
  </tr>
  <tr>
    <td>Two members stop working</td>
    <td>2 weeks</td>
    <td>High-level</td>
    <td>Intensive crunch</td>
    <td>Check on members and consult how to react with team leader</td>
  </tr>
  <tr>
    <td>Three members stop working</td>
    <td>5 days</td>
    <td>Extreme-level</td>
    <td>Features will have to be cut off from the project</td>
    <td>Check on members and consult how to react with team leader, and discuss with the design leader what has to be cut 
        off</td>
  </tr>
  <tr>
    <td>Minor bug (gameplay hindrance, visual malfunctioning...)</td>
    <td>2 weeks</td>
    <td>Minor-level</td>
    <td>QA testing and bug report usage</td>
    <td>Solving under QA lead's management</td>
  </tr>
  <tr>
    <td>Major bug (serious gameplay obstructor, game crash...)</td>
    <td>2 days</td>
    <td>From high-level to full stop</td>
    <td>Coding ethics</td>
    <td>Put as many people available as possible to work on it</td>
  </tr>
  <tr>
    <td>Github shenanigans</td>
    <td>1 day</td>
    <td>Full stop</td>
    <td>Use of different versions and branches</td>
    <td>Revert version, consult with a more knowledgeable person and keep calm</td>
  </tr>
  <tr>
    <td>Inaccurate estimations</td>
    <td>2-3 weeks</td>
    <td>From mid-level to extreme-level</td>
    <td>Work meetings and hacknplan statistics</td>
    <td>Dynamic planning corrections</td>
  </tr>
</table>

# Gantt Chart

For a more visual representation of the project's workload:

<img src="https://github.com/x-mat-studio/Project-2/blob/Wiki/Production%20Plan/Gantt.png"><br/>
_Gantt Chart. To see it in Full Resolution click [HERE](https://raw.githubusercontent.com/x-mat-studio/HeartsOfGreed/Wiki/Production%20Plan/Gantt.png)_

# Sprints' postmortems meetings summaries

In this section we will briefly comment on the group's reunions after every sprint, if it had a positive or negative balance, and any conclusion that we may arrive to on how to tackle future issues or parts of the project.

<table style="width:100%">
  <tr>
    <th>SPRINT</th>
    <th>SUMMARY</th>
    <th>BALANCE</th>
  </tr>
  <tr>
    <th>Sprint 1</th>
    <td>
      <ul>
        <li>Wiki quality was not as high as expected, due to a lack of standards from what the leader wanted: more 
        specificity will be provided in lead's orders</li>
        <li>There was a communication problem worth mentioning, which was solved: measures will be taken to avoid it</li>
        <li>Team attitude was valued positive and involved</li>
        <li>Project advances properly</li>
      </ul>
    </td>
    <td>Moderately positive</td>
  </tr>
  <tr>
    <th>Sprint 2</th>
    <td>
      <ul>
        <li>2 team members have dropped the degree in a very early stage of the project</li>
        <li>This has been considered the hardest sprint yet</li>
        <li>There has been a better communication</li>
        <li>No bug test has been done on the second week of the sprint</li>
        <li>The project advances at a good pace despite having lost two members</li>
      </ul>
    </td>
    <td>Very positive</td>
  </tr>
  <tr>
    <th>Sprint 3</th>
    <td>
      <ul>
        <li>Various members have reported a feeling of vertigo, as we are doing a lot of work, but we don't feel like advancements are being done at the adequate pace</li>
        <li>A lot of issues are code-wise are being solved, and the game starts having a clear structure</li>
      </ul>
    </td>
    <td>Positive, but not completely satisfying</td>
  </tr>
  <tr>
    <th>Sprint 4</th>
    <td>
      <ul>
        <li>A change om worktime from afternoon to morning has been done to augment productivity at other subjects</li>
        <li>The group has agreed on doing crunch for 2 days in order to avoid possible future problematics. Some of the group members have started feeling tired, but all agreed on advancing work as early as possible</li>
        <li>Overwork has led to some tension due to information being delievered poorly</li>
        <li>No testing has been done on one of the springs' week; although we moved it to the next day, more seriousness regarding testing will be demanded from now on</li>
        <li>We've stablished mandatory compilation after auto-merges to avoid unexpected bugs that appeared when testing on monday</li>
      </ul>
    </td>
    <td>Positive on the project, but taxing for some of the members</td>
  </tr>

  <tr>
    <th>Sprint 5</th>
    <td>
      <ul>
        <li>New timetable will be implemented, of 5 hours - x hours for every class done that day. Members will be permitted to rest for saturdays and holidays</li>
        <li>The main complain to this point is that there are part of the code (mainly UI and entity's position) that have had no coordination, therefore becoming annoying to work with or incomprehensible</li>
        <li>Some members have complained that tasks have been validated as completed when they were not</li>
        <li>It was a pleasant surprise to see that we could finish all hacknplan tasks in time</li>
        <li>It's encouraging that we can organize ourselves without any surprise drop from members of the group</li>
        <li>We have (supposedly) learned from the UI mistake, and will organize and plan in conjuction all logic before starting</li>
      </ul>
    </td>
    <td>Overall positive, specially since we think Alpha will be less exigent</td>
  </tr>

  <tr>
    <th>Sprint 6</th>
    <td>
      <ul>
        <li>Optimized code and functionalities have made the code easier to work with</li>
        <li>UI rework has increased productivity on that department</li>
        <li>Most members of the group have showed a positive and satisfied reaction to the current state of work</li>
      </ul>
    </td>
    <td>Very positive</td>
  </tr>

  <tr>
    <th>Sprint 7</th>
    <td>
      <ul>
        <li>A schedule of 4h per day except Saturday was stablished</li>
        <li>Testing was expanded to Sundays and Wednesday</li>
        <li>We concluded there was better communication than in the Vertical Slice milestone</li>
        <li>There was a lack of coordination on quests, which generated a very rigid code to work with that needed reworks; this was done to optimize time, but at the end, it costed us more for not having planned what missions there would be before implementing what missions the code was able to manage</li>
        <li>There was a division between people who had started losing motivation and those who made from the project something personal, and it should have been adressed before</li>
        <li>We shouldn't have had to get to the optimal point we did through extra hours and extra work; better planning was needed</li>
        <li>Hackplan, although vital, has proved to be treated like a joke, and will need a better working method to be less tedious and more centered to it's usefulness (for example, allowing to know who is working on which specific tasks)</li>
        <li>We were better prepared to tackle this milestone since we had done most of the heavy lifting on the Alpha</li>
      </ul>
    </td>
    <td>Tiring, but satisfying</td>
  </tr>

  <tr>
    <th>Sprint 8</th>
    <td>
      <ul>
        <li>We were better prepared to tackle this milestone since we had done most of the heavy lifting on the Alpha</li>
        <li>We got the opportunity to test the game at great length, and get a more defined idea on how to generate game feel</li>
        <li>We managed to do an incredibly stable Release that has yet to crush</li>
        <li>We feel like a team of 6 instead of a group of 3 + 3 (which was how the fusion of X-Mat studio and Gamusino Fighters felt at the beginning)</li>
        <li>Despite RTS not being a genre most liked, we managed to work passionately on most of the project</li>
        <li>We were able to say when to stop introducing features and just polish, despite all the things we had thought of implementing</li>
        <li>The experience on this project was key to evolve ourselves on a professional scale</li>

        <li>We are really burnt and very itching to start holidays, since we kept the working pace until the end</li>
      </ul>
    </td>
    <td>The final conclusion is a very proud (yet tired) team, both on results and performance</td>
  </tr>
</table>

# Work logs

As a way to account for the hours we have spent into this project, and to know every person's capability to correctly predict the time they spend on a certain task, so that we can make better plannings in future projects, we have recorded the estimated that every person gave to the tasks they took care of, and how much time they needed to complete it. It's important to note that the tasks that were done in conjunction with other members of the group will be fully attributed to each one of them (that is, if a task had an estimate of 4 hours, was completed in 3 hours, and it had 3 people working on it, all of them would get those numbers added to their count). As much as this may imbalance slightly the final results, it would be unffair to not count those hours, specially since most of the big blocks (design, specially dense code issues, testing...) had to be performed through different members in order to be done efficiently.

<table style="width:100%">
  <tr>
    <th>SPRINT</th>
    <th>MEMBER</th>
    <th>ESTIMATED TIME</th>
    <th>LOG TIME</th>
  </tr>
  <tr>
    <td>Sprint 1</td>
    <td></td>
    <td></td>
    <td></td>
    <tr>
      <td></td>
      <td>Basart, Ferran-Roger</td>
      <td>27h</td>
      <td>37h 55m</td>
      <tr>
      <td></td>
      <td>Carrasquet, David</td>
      <td>8h 30m</td>
      <td>0h</td>
      </tr>
      <tr>
      <td></td>
      <td>Guerrero, Aaron</td>
      <td>19h 30m</td>
      <td>28h</td>
      </tr>
      <tr>
      <td></td>
      <td>Hernández, Juan</td>
      <td>13h 30m</td>
      <td>12h 30m</td>
      </tr>
      <tr>
      <td></td>
      <td>Melenchon, Alex</td>
      <td>15h</td>
      <td>25h</td>
      </tr>
      <tr>
      <td></td>
      <td>Pérez, Oscar</td>
      <td>13h</td>
      <td>11h</td>
      </tr>
      <tr>
      <td></td>
      <td>Redondo, Jose Luís</td>
      <td>20h</td>
      <td>17h</td>
      </tr>
      <tr>
      <td></td>
      <td>Serrano, Adriá</td>
      <td>22h 30m</td>
      <td>11h 55m</td>
      </tr>
    </tr>
  </tr>
  <tr>
    <td>Sprint 2</td>
    <td></td>
    <td></td>
    <td></td>
    <tr>
      <td></td>
      <td>Basart, Ferran-Roger</td>
      <td>24h</td>
      <td>18h 30m</td>
      <tr>
      <td></td>
      <td>Guerrero, Aaron</td>
      <td>20h</td>
      <td>7h</td>
      </tr>
      <tr>
      <td></td>
      <td>Hernández, Juan</td>
      <td>1h</td>
      <td>2h</td>
      </tr>
      <tr>
      <td></td>
      <td>Melenchon, Alex</td>
      <td>27h</td>
      <td>7h</td>
      </tr>
      <tr>
      <td></td>
      <td>Pérez, Oscar</td>
      <td>24h</td>
      <td>15h 30m</td>
      </tr>
      <tr>
      <td></td>
      <td>Redondo, Jose Luís</td>
      <td>30h</td>
      <td>40h</td>
      </tr>
      <tr>
      <td></td>
      <td>Serrano, Adriá</td>
      <td>40h</td>
      <td>15h 15m</td>
      </tr>
    </tr>
  </tr>
  <tr>
    <td>Sprint 3</td>
    <td></td>
    <td></td>
    <td></td>
    <tr>
      <td></td>
      <td>Basart, Ferran-Roger</td>
      <td>79h</td>
      <td>28h 5m</td>
      <tr>
      <td></td>
      <td>Guerrero, Aaron</td>
      <td>26h</td>
      <td>14h</td>
      </tr>
      <tr>
      <td></td>
      <td>Melenchon, Alex</td>
      <td>49h</td>
      <td>36h 30m</td>
      </tr>
      <tr>
      <td></td>
      <td>Pérez, Oscar</td>
      <td>24h</td>
      <td>14h 30m</td>
      </tr>
      <tr>
      <td></td>
      <td>Redondo, Jose Luís</td>
      <td>47h</td>
      <td>19h</td>
      </tr>
      <tr>
      <td></td>
      <td>Serrano, Adriá</td>
      <td>114h 30m</td>
      <td>22h 20m</td>
      </tr>
    </tr>
  </tr>
  <tr>
    <td>Sprint 4</td>
    <td></td>
    <td></td>
    <td></td>
    <tr>
      <td></td>
      <td>Basart, Ferran-Roger</td>
      <td>77h</td>
      <td>67h 20m</td>
      <tr>
      <td></td>
      <td>Guerrero, Aaron</td>
      <td>80h</td>
      <td>55h</td>
      </tr>
      <tr>
      <td></td>
      <td>Melenchon, Alex</td>
      <td>15h</td>
      <td>32h</td>
      </tr>
      <tr>
      <td></td>
      <td>Pérez, Oscar</td>
      <td>62h</td>
      <td>35h</td>
      </tr>
      <tr>
      <td></td>
      <td>Redondo, Jose Luís</td>
      <td>24h</td>
      <td>26h</td>
      </tr>
      <tr>
      <td></td>
      <td>Serrano, Adriá</td>
      <td>89h 30m</td>
      <td>50h 34m</td>
      </tr>
    </tr>
  </tr>
  <tr>
    <td>Sprint 5</td>
    <td></td>
    <td></td>
    <td></td>
    <tr>
      <td></td>
      <td>Basart, Ferran-Roger</td>
      <td>3h</td>
      <td>13h</td>
      <tr>
      <td></td>
      <td>Guerrero, Aaron</td>
      <td>0h</td>
      <td>0h</td>
      </tr>
      <tr>
      <td></td>
      <td>Melenchon, Alex</td>
      <td>0h</td>
      <td>6h</td>
      </tr>
      <tr>
      <td></td>
      <td>Pérez, Oscar</td>
      <td>0h</td>
      <td>12h</td>
      </tr>
      <tr>
      <td></td>
      <td>Redondo, Jose Luís</td>
      <td>0h</td>
      <td>0h</td>
      </tr>
      <tr>
      <td></td>
      <td>Serrano, Adriá</td>
      <td>0h</td>
      <td>9h</td>
      </tr>
    </tr>
  </tr>
  <tr>
    <td>Sprint 6</td>
    <td></td>
    <td></td>
    <td></td>
    <tr>
      <td></td>
      <td>Basart, Ferran-Roger</td>
      <td>28h</td>
      <td>35h 10m</td>
      <tr>
      <td></td>
      <td>Guerrero, Aaron</td>
      <td>19h</td>
      <td>8h</td>
      </tr>
      <tr>
      <td></td>
      <td>Melenchon, Alex</td>
      <td>47h</td>
      <td>42h</td>
      </tr>
      <tr>
      <td></td>
      <td>Pérez, Oscar</td>
      <td>16h 30m</td>
      <td>18h 23m</td>
      </tr>
      <tr>
      <td></td>
      <td>Redondo, Jose Luís</td>
      <td>25h</td>
      <td>30h</td>
      </tr>
      <tr>
      <td></td>
      <td>Serrano, Adriá</td>
      <td>48h</td>
      <td>27h 50m</td>
      </tr>
    </tr>
  </tr>
  <tr>
    <td>Sprint 7</td>
    <td></td>
    <td></td>
    <td></td>
    <tr>
      <td></td>
      <td>Basart, Ferran-Roger</td>
      <td>78h</td>
      <td>88h 55m</td>
      <tr>
      <td></td>
      <td>Guerrero, Aaron</td>
      <td>58h</td>
      <td>83h 3m</td>
      </tr>
      <tr>
      <td></td>
      <td>Melenchon, Alex</td>
      <td>31h</td>
      <td>34h</td>
      </tr>
      <tr>
      <td></td>
      <td>Pérez, Oscar</td>
      <td>12h</td>
      <td>59h 25m</td>
      </tr>
      <tr>
      <td></td>
      <td>Redondo, Jose Luís</td>
      <td>58h</td>
      <td>4h</td>
      </tr>
      <tr>
      <td></td>
      <td>Serrano, Adriá</td>
      <td>24h</td>
      <td>45h 20m</td>
      </tr>
    </tr>
  </tr>
  <tr>
    <td>Sprint 8</td>
    <td></td>
    <td></td>
    <td></td>
    <tr>
      <td></td>
      <td>Basart, Ferran-Roger</td>
      <td>86h 50m</td>
      <td>60h 8m</td>
      <tr>
      <td></td>
      <td>Guerrero, Aaron</td>
      <td>43h</td>
      <td>28h 30m</td>
      </tr>
      <tr>
      <td></td>
      <td>Melenchon, Alex</td>
      <td>46h</td>
      <td>47h 5m</td>
      </tr>
      <tr>
      <td></td>
      <td>Pérez, Oscar</td>
      <td>26h</td>
      <td>54h 35m</td>
      </tr>
      <tr>
      <td></td>
      <td>Redondo, Jose Luís</td>
      <td>53h</td>
      <td>32h</td>
      </tr>
      <tr>
      <td></td>
      <td>Serrano, Adriá</td>
      <td>20h</td>
      <td>53h</td>
      </tr>
    </tr>
  </tr>
</table>

# Final team feedback

Finally, we decided to exchange opinions between the members of the group. Those are the results:
<ul>
Aarón Guerrero:
  <ul>
   <li>Was able to take a neutral stand on polarized conflicts</li>
   <li>Corrected his faults as a leader whenever we pointed them out</li>
   <li>Kept focus on our commitments and helped and all sectors of the development</li>
   <li>His strong personality sometimes left us stuck with a problem without reaching a quick solution</li>
   <li>His demotivation on the project (due to our goals and restrictions on it being limited by the "investor") caused discomfort, and should have been talked about openly to adopt a more adjusted planning</li>
  </ul>

<br>
Adrià Serrano:
  <ul>
   <li>His cool-headed and realistic approach to problems helped keep the project into a more realistic scope</li>
   <li>His high eloquency, initiative and good ideas helped us be on the right track during most of the development</li>
   <li>Despite his attention to detail on his passions, he has been neglecting the artistc part a bit, since it was, from all the roles he took, the one he had less interest in</li>
  </ul>

<br>
Alex Melenchón:
  <ul>
   <li>His hard-working habits and clean code generated a marvelous hierarchical pathfinding, along many great features</li>
   <li>His chill and empathetic attitude generated no tension and made him a solid working partner</li>
   <li>He has shown signs to not ask for help, especially emotionally, when he felt overwhelmed by a high workload that should have been better distributed</li>
   <li>His softhearted attitude made it feel like he could improve on making people listen to him with more forcefulness</li>
  </ul>

<br>
Ferran-Roger Basart:
  <ul>
   <li>His hard-working nature came in handy when doing weary tasks that took a lot of time; he also generated little tension due to his relaxed attitude</li>
   <li>He consistently holds a fresh viewpoint on how to tackle challenged</li>
   <li>He tends to start coding before having done a full research on what he's working with</li>
   <li>His code is very self-centric, meaning it doesn't always work as flexibly as needed with other's code (it's not as generalist as desirable)</li>
   <li>He should have more involment with the team and rely more on others to share his work</li>
  </ul>

<br>
José Luis Redondo:
  <ul>
   <li>He is a very passionate and enthusiastic person whose honesty and great comprehension of the general functioning of the code make him an ideal Lead Programmer</li>
   <li>His hard-working nature and great coding skills led to clear and functional code that served as a guideline for most of us</li>
  <li>His honed skills to detect where possible bugs may be results indispensable to solve small problems at fast speeds</li>
  <li>He is very emotional, for good and for bad, and despite his clear and resulting efforts to keep a good working ambiance for everyone, he sometimes is too stubborn</li>
  <li>Because he is so focused on programming, there have been some disonances with what desginers had in mind and what actually resulted</li>
  </ul>

<br>
Oscar Pérez:
  <ul>
   <li>He is very passionate about having optimal and efficient code</li>
   <li>His methodic, rational and organized approach results in very clean code</li>
   <li>His clear mind has proven very helpful on tackling major problematic features that were new to us (like Fog of War and Minimap, which he implemented by himself)</li>
   <li>He sometimes spends too much time trying to optimize features when other parts of the project were not as completed</li>
  </ul>
</ul>

# Used tools

As for the organization of the team we have used:
	<ul>
        <li>Discord: work meetings and communication</li>
	<li>GanttPRO: Gantt chart creation</li>
        <li>HacknPlan: task management</li>
        <ul>
          <li>Through this tool we have visible all the tasks to be completed and when, as well as being useful to make the estimate of work time, the real work time, the people to which every task is assigned, and the necessary feedback to consider in the post-mortem meetings and during the work process.</li>
        </ul>
	<li>Twitter: spreading of our project</li>
	<li>WhatsApp: immediate notifications between group members</li>
	</ul>


<br> <br> <br>
***
> * Go to the [Previous Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki/QA-Plan).<br> 
> * Return to [Main Page](https://github.com/x-mat-studio/HeartsOfGreed/wiki). 
***
> _We are not the owners of all the information or images of this wiki, however you can use the information on this wiki for non-commercial projects._
***