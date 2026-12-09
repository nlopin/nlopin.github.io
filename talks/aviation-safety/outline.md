# Aviation safety for software engineers

A 30-minute talk. Each point has an aviation practice and a real event.
The talk does not state the software parallels. The audience draws them.
The "Cook" line links the point to a principle from Richard Cook's "How Complex Systems Fail" (about 1998–2000).
Plan about 2 minutes for each point, plus an opening of about 6 minutes and a short close.

## Opening (6 min)

1. **Walk, drive, take the train or fly?**
   Per billion passenger-kilometres in Great Britain (2015–2024 average, DfT table RAS0203), walking kills 18.9 people, a car kills 1.1, and a train kills 0.2. Air travel rounds to 0.0.
   IATA's fatality risk for 2021–2025 is 0.12 per million flights. A passenger can fly every day for about 23,000 years before a crash that kills everyone on board.
2. **Not every accident kills.**
   In 2025, IATA counted 51 airline accidents on 38.7 million flights. 8 were fatal. In the other 43, nobody died.
   ICAO Annex 13 has three levels: an incident could affect safety, a serious incident is an accident that almost happened, and an accident has a death, a serious injury or major damage.
   Aviation learns from the events in which nobody died. NASA's ASRS receives more than 10,000 voluntary reports each month.
3. **Air Canada 759, San Francisco, 2017.**
   At night, the crew lined up with a taxiway where four airliners waited. The aircraft passed over the first one at 100 ft. The crew went around, and the lowest point was about 60 ft, over the second one. Nobody was hurt. It was a serious incident, and the NTSB investigated it in full.
4. **Swiss cheese.** Cook #1–#3: complex systems are hazardous, so people defend them with many layers. A catastrophe needs multiple failures.
   Cook #5: the system always runs with some defects. James Reason's model shows the same idea: an accident occurs only when the holes in the layers align.
   The 10 points below are the layers that pilots add.

## Ten points

1. **Why does an airliner have two pilots?**
   One pilot is the pilot flying (PF). The other is the pilot monitoring (PM). The PM does not fly. The PM watches the aircraft and the PF, and calls out each deviation.
   The machines use the same idea. For a CAT III autoland, the crew engages both autopilots, and the two autopilots monitor each other.
   Cook #9: each operator has two roles, to produce and to defend against failure. Aviation gives the two roles to two people.

2. **Crew Resource Management (CRM): the monitor must speak.**
   At Tenerife (1977) and on United 173 (1978), crew members saw the danger but did not challenge the captain. CRM came from these accidents.
   CRM aims for a shallow authority gradient: the captain decides, and anyone can say "stop".
   Cook #16: safety is a property of the whole system, not of one person. The best captain is not safe if nobody can correct the captain.

3. **Briefings and standard operating procedures (SOPs).**
   Before each departure and approach, the crew briefs the plan, the threats, and the actions if the plan fails. SOPs make sure that each pilot knows what the other pilot will do next.
   The checklist came from a crash too: the Boeing Model 299 in 1935.
   Cook #12: practitioners prepare retreat paths before they need them. A briefing is a retreat path that the crew makes before the approach.

4. **Cross-check before an irreversible action.**
   At Kegworth (1989), the left engine was damaged, but the crew shut down the right engine. Now, before a pilot moves an engine fire handle, the other pilot must confirm it.
   Cook #2: the system stays safe because of many small defences. A cross-check is one more layer between a slip and a catastrophe.

5. **The five hazardous attitudes.**
   Pilot training names five attitudes and an antidote for each one:
   - Anti-authority: "The rules are not for me." Antidote: "Follow the rules."
   - Impulsivity: "Do something now!" Antidote: "Not so fast. Think first."
   - Invulnerability: "It will not happen to me." Antidote: "It can happen to me."
   - Macho: "I can do it." Antidote: "Taking chances is foolish."
   - Resignation: "What is the use?" Antidote: "I am not helpless."

   Cook #10: each action is a gamble. A good result does not prove that the decision was good. The risky landing that worked was still a gamble.

6. **Get-there-itis and other biases.**
   Plan continuation bias pushes a crew to land at the destination in bad conditions. The antidote is a go-around: a normal decision with set criteria, and nobody blames the crew for it.
   Flight Safety Foundation research found that only about 3% of unstable approaches end in a go-around.
   Cook #11: organisations do not say clearly how much risk is acceptable. The person at the "sharp end" makes that decision under pressure. Go-around criteria make the decision before the pressure starts.

7. **Fly ahead of the aircraft.**
   A pilot who is "behind the aircraft" only reacts to what already occurred. A pilot who is ahead of it knows the current state and expects the next state. This is situational awareness.
   Example: fuel in a holding pattern. The trend shows when the fuel goes below the final reserve, so the crew diverts before it must declare "MAYDAY FUEL".
   Cook #6: a catastrophe is always near. Cook #12: experts look for early signs of degradation, before the failure is visible.

8. **The brain is a single-channel processor.**
   At capacity, the brain does load shedding: it ignores some stimuli in an instinctive order. Hearing goes first, so pilots do not hear loud alarms. On Air France 447 (2009), the stall warning sounded for 54 seconds without a break, and the crew never identified the stall.
   "Aviate, navigate, communicate" is the order in which to shed tasks. On Eastern 401 (1972), the whole crew focused on a failed landing-gear bulb, and nobody flew the aircraft.
   Cook #8: after an accident, we know which alarm was important, so it looks obvious. Inside the cockpit, it was one sound among many. Ask "Why did it make sense to them?", not "Why did they ignore it?"

9. **PIOSEE: a decision framework for stress.**
   Problem, Information, Options, Select, Execute, Evaluate. The crew does not do the first action that comes to mind. After the action, the crew checks the result and starts the loop again.
   Example: Qantas 32 (2010). An engine burst after takeoff from Singapore. The crew held for about 50 minutes, worked through the checklists, and landed overweight. After the landing, engine 1 did not shut down: a new problem and a new loop.
   Cook #10: each action is a gamble. The "Evaluate" step accepts this: the crew checks the result because the action can fail.

10. **Illusions: do not trust your senses, trust your instruments.**
    In cloud, the inner ear lies. Acceleration feels like a climb, and a slow turn feels like level flight. Pilots experience these illusions in training, so they recognise them and trust the instruments.
    Pilots also practise failures in the simulator, so that the first real failure is not the first one they see.
    Cook #18: operations without failure need experience with failure. People must see the edge of safe performance to stay away from it.

**Close (1 min).** Cook #7: there is no single "root cause". After an accident, do not look for the person to blame. Look for the layer that did not catch the error.
Cook #17: people create safety each day. Aviation is safe because it expects pilots to make errors and builds a system that catches them.

## Parked points

These points did not fit in 30 minutes. Use them to replace a point or to answer questions.

- **Near-miss reports.** Since 1976, NASA's Aviation Safety Reporting System (ASRS) gives pilots limited immunity when they report their own errors. Cook #15: a fix that targets "human error" does not prevent the next accident.
- **Automation surprise.** On Air France 447, the crew did not understand the aircraft's mode after the autopilot disconnected. Cook #14: a change removes old failures and adds new, rare failures.
- **The sterile cockpit rule.** After Eastern 212 (1974), the FAA banned non-essential talk below 10,000 feet.
- **Standard words and readback.** On Avianca 52 (1990), the crew said "priority" and not "emergency", and the aircraft ran out of fuel.
- **Expertise changes.** Cook #13: each team has experts and trainees, and experts leave. The PF and PM roles let a junior pilot fly under supervision.

## Sources

- Richard I. Cook, "How Complex Systems Fail": https://how.complexsystems.fail/
- UK Department for Transport, table RAS0203, passenger casualty rates by mode: https://www.gov.uk/government/statistical-data-sets/reported-road-accidents-vehicles-and-casualties-tables-for-great-britain
- IATA Annual Safety Report 2025: https://www.iata.org/en/publications/safety-report/executive-summary
- NTSB report AIR-18/01, Air Canada 759: https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR1801.pdf
- NASA ASRS: https://asrs.arc.nasa.gov/
