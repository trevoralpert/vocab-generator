# Logical Fallacy Lessons - Portable Export 📦

This folder contains 5 complete, AI-generated vocabulary lessons for teaching logical fallacies using Direct Instruction methodology.

## 📚 Lessons Included

1. **Ad Hominem** - Attacking the person instead of the argument
2. **Straw Man Fallacy** - Distorting an argument to make it easier to attack  
3. **Slippery Slope** - Claiming a small step will lead to extreme consequences
4. **Appeal to Authority** - Using dubious authority to support a claim
5. **False Dilemma** - Presenting only two options when more exist

Each lesson is ~15-25 minutes and includes:
- Clear definitions with rules (A, B, C structure)
- Positive examples (what IS the fallacy)
- Negative examples (what is NOT the fallacy)
- Practice questions
- Visual displays
- Correction procedures

## 🚀 How to Use in Your Web App

### Step 1: Copy the Files

```bash
# Copy to your project
cp -r fallacy-lessons-for-export/lessons /path/to/your-app/src/data/
```

### Step 2: Load a Lesson

```typescript
// In your React/Next.js component
import lesson from './data/lessons/vocabulary-ad-hominem.json';

// Lesson structure
interface Lesson {
  id: string;
  title: string;
  description: string;
  prerequisites: string[];
  correctionProcedure: string;
  steps: LessonStep[];
}
```

### Step 3: Render the Lesson

**Option A: Use Our Ready-Made Components** ✨

We've already created complete React components for you! Just copy this folder to your app:

```bash
# Copy the complete web app components
cp -r src/app/fallacy-lessons /path/to/your-app/src/app/

# Then navigate to:
http://localhost:3000/fallacy-lessons
```

**Option B: Build Your Own Player**

```typescript
function SimpleLessonPlayer({ lesson }) {
  const [stepIndex, setStepIndex] = useState(0);
  const step = lesson.steps[stepIndex];
  
  return (
    <div>
      {/* Visual Display */}
      <div className="visual">
        <h2>{step.visual.content.text}</h2>
        <p>{step.visual.content.subtitle}</p>
      </div>
      
      {/* Teacher Dialogue */}
      <div className="dialogue">
        <p>{step.teacher}</p>
      </div>
      
      {/* Student Response */}
      {step.responseType !== 'none' && (
        <input 
          placeholder="Your answer..."
          onSubmit={(value) => checkAnswer(value, step)}
        />
      )}
      
      <button onClick={() => setStepIndex(stepIndex + 1)}>
        Next
      </button>
    </div>
  );
}
```

## 📋 Lesson Step Structure

Each step includes:

```typescript
interface LessonStep {
  id: number;                    // Step number
  teacher: string;               // What teacher says
  expectedResponse: string;      // Expected student answer
  responseType: string;          // 'none' | 'exact' | 'contains' | 'action'
  keywords: string[];           // Keywords for validation
  action: string;               // Physical action (if applicable)
  part: string;                 // Lesson phase (Introduction, Core Meaning, etc.)
  note: string;                 // Teaching note
  isDemo: boolean;              // Is this a demonstration?
  visual: {                     // Visual display
    type: string;               // Visual type
    content: {
      text: string;             // Main text
      subtitle?: string;        // Supporting text
    }
  }
}
```

## 🎨 Visual Types

- **text_only** - Simple text display
- **demo** - Gesture/demonstration
- **worksheet** - Problem format
- **problem** - Test question
- **lines** - Visual counting
- **boxes_units** - Box representations

## ✅ Response Validation

```typescript
function checkAnswer(userInput: string, step: LessonStep): boolean {
  switch (step.responseType) {
    case 'none':
      return true; // Just continue
    
    case 'exact':
      return userInput.toLowerCase().trim() === 
             step.expectedResponse.toLowerCase().trim();
    
    case 'contains':
      return step.keywords.some(keyword =>
        userInput.toLowerCase().includes(keyword.toLowerCase())
      );
    
    case 'action':
      // Handle gesture/physical response
      return true;
  }
}
```

## 🎯 Lesson Phases

Each lesson follows this structure:

1. **Introduction: Context from Source** - Real-world example
2. **Step 1: Core Meaning** - Definition and rule (A, B, C)
3. **Step 2: Positive Boundary** - Examples of the fallacy
4. **Step 3: Negative Boundary** - Non-examples (close but not quite)
5. **Step 4: Test Understanding** - Practice questions
6. **Step 5: Connect to Source** - Return to original example

## 🔧 Quick Integration Examples

### React Component

```typescript
import { useState } from 'react';
import adHominemLesson from './lessons/vocabulary-ad-hominem.json';

export function LessonApp() {
  const [currentStep, setCurrentStep] = useState(0);
  const step = adHominemLesson.steps[currentStep];
  
  return (
    <div>
      <h1>{adHominemLesson.title}</h1>
      <p>Step {currentStep + 1} of {adHominemLesson.steps.length}</p>
      
      <div className="visual">
        <h2>{step.visual.content.text}</h2>
        <p>{step.visual.content.subtitle}</p>
      </div>
      
      <div className="dialogue">
        <strong>Teacher:</strong>
        <p>{step.teacher}</p>
      </div>
      
      <button onClick={() => setCurrentStep(currentStep + 1)}>
        Next →
      </button>
    </div>
  );
}
```

### Vue Component

```vue
<template>
  <div>
    <h1>{{ lesson.title }}</h1>
    <div class="visual">
      <h2>{{ currentStep.visual.content.text }}</h2>
      <p>{{ currentStep.visual.content.subtitle }}</p>
    </div>
    <div class="dialogue">
      <p>{{ currentStep.teacher }}</p>
    </div>
    <button @click="nextStep">Next</button>
  </div>
</template>

<script>
import adHominemLesson from './lessons/vocabulary-ad-hominem.json';

export default {
  data() {
    return {
      lesson: adHominemLesson,
      stepIndex: 0
    }
  },
  computed: {
    currentStep() {
      return this.lesson.steps[this.stepIndex];
    }
  },
  methods: {
    nextStep() {
      if (this.stepIndex < this.lesson.steps.length - 1) {
        this.stepIndex++;
      }
    }
  }
}
</script>
```

### Plain HTML/JavaScript

```html
<!DOCTYPE html>
<html>
<head>
  <title>Fallacy Lessons</title>
</head>
<body>
  <div id="lesson-container">
    <h1 id="title"></h1>
    <div id="visual"></div>
    <div id="dialogue"></div>
    <button id="next-btn">Next</button>
  </div>

  <script type="module">
    import lesson from './lessons/vocabulary-ad-hominem.json';
    
    let stepIndex = 0;
    
    function renderStep() {
      const step = lesson.steps[stepIndex];
      
      document.getElementById('title').textContent = lesson.title;
      document.getElementById('visual').innerHTML = `
        <h2>${step.visual.content.text}</h2>
        <p>${step.visual.content.subtitle || ''}</p>
      `;
      document.getElementById('dialogue').textContent = step.teacher;
    }
    
    document.getElementById('next-btn').addEventListener('click', () => {
      if (stepIndex < lesson.steps.length - 1) {
        stepIndex++;
        renderStep();
      }
    });
    
    renderStep();
  </script>
</body>
</html>
```

## 📦 File Size

- **Total**: ~500KB for all 5 lessons
- **Per Lesson**: ~100KB average
- **Format**: JSON (easy to parse)

## 🎓 Educational Methodology

Based on **Engelmann's Direct Instruction**:
- Explicit teaching
- Structured progression
- Immediate feedback
- Faultless communication
- Error correction procedures

## 🤖 AI Integration

These lessons work great with AI voice assistants:

```typescript
// OpenAI Realtime API
const response = await openai.chat.completions.create({
  model: "gpt-4",
  messages: [
    {
      role: "system",
      content: `You are teaching this lesson: ${JSON.stringify(lesson)}`
    },
    {
      role: "user", 
      content: "I'm ready to learn"
    }
  ]
});

// Text-to-Speech for teacher dialogue
const speech = await openai.audio.speech.create({
  model: "tts-1",
  voice: "alloy",
  input: step.teacher
});
```

## 📱 Mobile Support

All lessons work on:
- ✅ Desktop browsers
- ✅ Mobile browsers (iOS/Android)
- ✅ Tablets
- ✅ Progressive Web Apps (PWAs)

## 🎨 Styling Tips

The lessons come with visual types. Here's suggested CSS:

```css
.visual {
  background: linear-gradient(to right, #f0f9ff, #e0e7ff);
  padding: 2rem;
  border-radius: 1rem;
  text-align: center;
}

.dialogue {
  background: white;
  padding: 1.5rem;
  border-left: 4px solid #3b82f6;
  margin: 1rem 0;
}

.demo {
  background: #fef3c7;
  border: 2px solid #fbbf24;
  padding: 2rem;
}
```

## 💡 Pro Tips

1. **Save Progress** - Use localStorage to track which step users are on
2. **Add Audio** - Use Web Speech API or OpenAI TTS for teacher voice
3. **Track Stats** - Log completion rates and time per lesson
4. **Gamify** - Add points, badges, or certificates
5. **Adaptive** - Skip known material based on user performance

## 🐛 Troubleshooting

**Q: Lesson won't load?**  
A: Check the file path matches your import statement

**Q: Visual not displaying?**  
A: Make sure you handle all visual types (text_only, demo, worksheet, etc.)

**Q: Response validation not working?**  
A: Use `.toLowerCase().trim()` on user input before comparing

## 📞 Need Help?

These lessons were generated using the vocabulary-generator system in the parent repo. Check the main README for more details on:
- Generating more lessons
- Customizing lesson structure
- Batch generation
- Quality evaluation

## 📄 License

These lessons are generated content. Check the parent repo's LICENSE file for usage terms.

---

**Ready to teach critical thinking? Drop these files in your app and go!** 🚀

