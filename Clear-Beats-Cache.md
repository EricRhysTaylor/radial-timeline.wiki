Based on the code analysis, here's what the "Clear beats cache" command does:

## Purpose of Clear Beats Cache

The beats cache (`processedBeatContexts`) prevents the AI from reprocessing scenes that have already been analyzed. Here's how it works:

### **Cache Mechanism**
- When a scene with `BeatsUpdate: Yes` is successfully processed, the plugin stores a unique identifier in the cache
- The identifier is based on the scene triplet: `"prevScene-currentScene-nextScene"` (e.g., `"12-13-14"`)
- For subplot processing, it includes the subplot name: `"subplot-MainPlot-12-13-14"`

### **Why You Need to Clear It**
The cache protects against:
1. **Accidental reprocessing** - If you run the beats commands again, scenes already processed will be skipped
2. **API cost control** - Prevents unnecessary duplicate API calls
3. **Data integrity** - Avoids overwriting beats you've manually edited

### **When to Clear the Cache**
You should clear the cache when:
- **Manual edits** - You've manually modified the AI-generated beats and want them reprocessed
- **Changed prompts** - You've updated the AI prompt/system message and want fresh analysis
- **New scenes** - You've added scenes between existing ones, changing the triplet context
- **Model changes** - You've switched AI models and want analysis with the new model
- **Bug fixes** - After fixing issues with the beats processing logic

### **What Happens When You Clear**
- Removes all cached triplet identifiers from `processedBeatContexts`
- Next time you run "Update beats" commands, ALL flagged (BeatsUpdate = Yes) scenes will be processed again
- You'll see "Skipped - Already processed" messages disappear

The cache essentially remembers "I've already analyzed this specific scene in this specific context" and won't touch it again unless you explicitly clear the cache.