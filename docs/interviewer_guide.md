# Interviewer Guide

## Recommended Challenge

**Train a Reinforcement Learning Agent to Play Snake**

This challenge is suitable for AI Engineer, ML Engineer, Robotics RL Intern, and
junior Computer Vision + AI candidates. The repository provides a simplified
Snake environment so candidates can focus on agent training, state design,
reward design, evaluation, and explanation.

## Suggested Interview Flow

First round: take-home assignment, 3 to 4 hours, no more than half a day.

Second round: 15 to 20 minute walkthrough of the candidate's code and reasoning,
followed by one small modification to assess transfer and debugging ability.

Optional live discussion: 60 to 90 minutes for candidates where live reasoning is
especially important.

## Candidate Deliverables

- Runnable code: `train.py`, `agent.py`, `README.md`
- A trained model file, such as `model.pt`
- A short report covering algorithm choice, state/observation design, reward
  design, training duration, final average score, success rate, survival steps,
  problems encountered, and future improvements

## Constraints

- Candidates may use Python, PyTorch, TensorFlow, or Gymnasium
- A top score is not required, but the training logic must be explained clearly
- Candidates must not copy a complete existing Snake AI project
- Documentation and examples are allowed, but external code sources must be
  cited
- The main signal is whether the candidate understands the training process,
  not whether they can reuse a full project

## Scoring Rubric

| Dimension | Weight | What to Look For |
| --- | ---: | --- |
| RL fundamentals | 25% | Understanding of state, action, reward, policy, and episode |
| Reward design | 20% | Avoids sparse reward issues, penalizes collisions, encourages food-seeking behavior |
| Engineering implementation | 20% | Code runs, structure is clear, and parameters are reasonable |
| Training and evaluation | 20% | Includes training curves or metrics, average score, baseline comparison, and repeated evaluation |
| Debugging and communication | 15% | Explains failure modes, debugging steps, and improvement ideas |

## Follow-Up Questions

- Why did you design the state representation this way?
- What is your action space: turn left/right/go straight, or absolute directions?
- Why did you choose DQN, PPO, Q-learning, or another algorithm?
- Can reward shaping teach the model the wrong behavior?
- How do you know the model learned rather than getting lucky?
- Would the model still work on a larger map?
- If training does not converge, how would you debug it?
- Did you set random seeds? Are the results stable?
- How do you prevent the agent from only learning to loop without eating food?
- If this were deployed in robotics or autonomous driving, what would be missing
  compared with the real world?

## Live Modification Ideas

Choose one small modification. The candidate does not need to implement all of
them.

- Add two food types: one positive and one negative
- Randomize the map size
- Add obstacles
- Limit the agent to partial local vision
- Make rewards sparse, only rewarding the agent when it eats food

Candidates who understand AI training can usually explain why the model learns,
why it fails, and how they would improve it. Candidates who only copied code
often struggle once the environment changes.

## Robotics-Oriented Alternative

For a more robotics-oriented candidate, replace Snake with **2D robot
navigation**: a small robot moves from a start point to a goal without hitting
walls. This is closer to navigation, path planning, and safety constraints, but
the same evaluation dimensions still apply.
