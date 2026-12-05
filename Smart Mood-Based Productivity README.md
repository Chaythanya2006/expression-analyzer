# Smart Mood-Based Productivity Assistant

## 1. Project Overview

The Smart Mood-Based Productivity Assistant is a beginner-friendly workflow automation project developed using n8n.cloud.

The system takes a user's mood as input and provides a suitable productivity recommendation, motivational message, and task suggestion.

The workflow uses predefined rules and conditional routing. It does not require external APIs, databases, Google Sheets, Gmail, or AI services.

## 2. Objectives

- To demonstrate workflow automation using n8n.cloud.
- To provide productivity suggestions based on mood.
- To implement conditional routing using the Switch node.
- To create a simple and efficient automation system.
- To reduce the effort of manually deciding daily tasks.

## 3. Technologies Used

- n8n.cloud
- Manual Trigger
- Edit Fields Node
- Switch Node
- Workflow Automation

## 4. Workflow Architecture

Manual Trigger → Set Mood Input → Switch Node → Mood-Based Recommendation

The workflow contains four branches:

- Happy
- Stressed
- Tired
- Motivated

## 5. Features

### Happy Mood
Recommendation: Use your positive energy.

Motivation: Happiness is the fuel for success!

Task: Complete your most important task.

### Stressed Mood
Recommendation: Take a 10-minute relaxation break.

Motivation: One step at a time. You can do this.

Task: Complete one small task.

### Tired Mood
Recommendation: Take a short rest.

Motivation: Rest is also part of productivity.

Task: Organize your study materials.

### Motivated Mood
Recommendation: Start your biggest challenge.

Motivation: Your dedication creates your future!

Task: Study or work for 30 minutes.

## 6. How the Project Works

1. The Manual Trigger starts the workflow.
2. The Edit Fields node sets the user's mood.
3. The Switch node checks the mood value.
4. The workflow routes to the corresponding branch.
5. The selected branch generates a recommendation, motivational message, and task.
6. The result is displayed in the node output.

## 7. Advantages

- Beginner-friendly implementation.
- No external integrations required.
- Easy to test and demonstrate.
- Supports multiple mood conditions.
- Simple and understandable workflow structure.
- Demonstrates practical workflow automation.

## 8. Limitations

- Recommendations are predefined.
- No mood history is stored.
- The current Manual Trigger version requires manual execution.
- It is not an AI-based or clinical mood assessment system.

## 9. Future Enhancements

- Add an interactive n8n Form Trigger.
- Allow users to select their mood through a public form.
- Add more personalized productivity recommendations.
- Add daily scheduling.
- Generate a productivity summary.

## 10. Conclusion

The Smart Mood-Based Productivity Assistant demonstrates how workflow automation can be used to support productivity through simple decision-making logic.

The project provides different recommendations based on mood and showcases the practical use of Manual Trigger, Edit Fields, and Switch nodes in n8n.cloud.
