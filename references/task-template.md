# Task Template for Development Agents

This is a detailed template to use when assigning tasks to development agents (Cursor, Kiro, Trae, etc.).

## Template Structure

```markdown
## Task: [Concise Task Name]

### Background
[Explain WHY this feature is needed and WHAT the current state is]

Example:
The admin can add and edit equipment, but there's no way to delete unwanted equipment. Need to add delete functionality to the equipment detail page.

### Required Features

**1. [Feature Name]**
- Requirement 1
- Requirement 2
- Requirement 3

**2. [Feature Name]**
- Requirement 1
- Requirement 2

### Implementation Suggestions

**Option 1: [Option Name]**
- Description: Brief description of the approach
- Implementation: Key implementation details
- Pros: Advantage 1, Advantage 2
- Cons: Disadvantage 1

**Option 2: [Option Name] (Recommended)**
- Description: Brief description of the approach
- Implementation: Key implementation details
- Pros: Advantage 1, Advantage 2
- Cons: Disadvantage 1

**Recommendation**: Option 2 because [reason].

### Code Location

**Files to modify**:
- `path/to/file1.jsx` - [what to change]
- `path/to/file2.jsx` - [what to change]

**Specific changes**:
1. In `File1.jsx`:
   - Line X: Add state for xxx
   - Line Y: Add handler function

2. In `File2.jsx`:
   - Line X: Import new component

### Acceptance Criteria
- [ ] The delete button appears on equipment detail page (admin only)
- [ ] Clicking delete shows confirmation dialog
- [ ] Confirming delete successfully removes equipment
- [ ] After deletion, navigate to the equipment's tab list
- [ ] Deletion failure shows error message
- [ ] Canceling delete does nothing
- [ ] Code style follows project conventions
- [ ] Permission control works (visitors can't see delete button)

### Notes
- **Important**: Delete is irreversible, must have confirmation step
- **UX**: Use red color for delete button to indicate danger
- **Navigation**: After deletion, use `equipment.tab` to navigate back
- **Error Handling**: Complete try-catch with user-friendly alerts

Please start implementation!
```

## Key Principles

1. **Be Specific** - Provide clear, actionable requirements
2. **Give Context** - Explain why the feature is needed
3. **Offer Options** - Present multiple approaches when appropriate
4. **Define Success** - Clear acceptance criteria
5. **Add Warnings** - Note potential pitfalls or important constraints
6. **Location Guidance** - Specify exact files and line numbers when possible

## Example: Complete Task Assignment

```markdown
## Task: Implement Equipment Deletion Feature

### Background
The admin can add and edit equipment, but there's no way to delete unwanted equipment. Need to add delete functionality to the equipment detail page so administrators can remove obsolete or incorrect equipment entries.

### Required Features

**1. Delete Button in Navigation**
- Add a "Delete Equipment" button in the top navigation bar
- Position: Left of the "Edit Equipment" button
- Styling: Red background (danger color), trash icon
- Visibility: Only visible when `isAdmin` is true

**2. Delete Confirmation Dialog**
- Show confirmation dialog when delete button is clicked
- Display: "Are you sure you want to delete equipment「{name}」? This action cannot be undone!"
- Two buttons: "Cancel" and "Confirm Delete"
- Don't delete immediately - require explicit confirmation

**3. Delete Logic**
- Call Supabase DELETE API on confirmation
- On success: Show success alert, navigate to `/{equipment.tab}`
- On failure: Show error alert with error message, stay on current page
- Prevent duplicate submissions during deletion

### Implementation Suggestions

**Option 1: Browser Native Confirm**
Simple but less polished:
```javascript
if (!confirm(`Delete equipment「${equipment.name}」?`)) return
// proceed with deletion
```

**Option 2: Custom Modal (Recommended)**
Better UX, consistent with project style:
- Create modal component with backdrop and animation
- Use Framer Motion for smooth transitions
- Match existing UI patterns in the project

**Recommendation**: Option 2 provides better UX and matches the project's design quality.

### Code Location

**File**: `src/components/equipment/EquipmentDetail.jsx`

**Changes**:
1. Add state (after line 27):
   - `showDeleteConfirm`: boolean
   - `deleting`: boolean

2. Add handler function (after `handleBack` function):
   ```javascript
   const handleDelete = async () => {
     // implementation
   }
   ```

3. Update navigation bar (around line 170-180):
   - Add delete button before edit button
   - Wrap in `{isAdmin && ...}` check

4. Add confirmation modal (before closing motion.div tag):
   - Modal with backdrop
   - Confirmation message
   - Cancel and confirm buttons
   - Loading state support

### Acceptance Criteria
- [ ] Delete button displays in detail page navigation (admin only)
- [ ] Clicking delete button shows custom confirmation dialog
- [ ] Confirmation dialog shows equipment name and warning
- [ ] Confirming delete successfully removes equipment from database
- [ ] After successful deletion, navigates to equipment's tab list
- [ ] Failed deletion shows error message
- [ ] Canceling closes dialog without deleting
- [ ] Delete button shows "Deleting..." state and is disabled during deletion
- [ ] Modal has smooth fade-in animation
- [ ] Code follows project conventions (Framer Motion, Tailwind classes)
- [ ] Non-admin users cannot see or access delete functionality

### Notes
- **Security**: Always verify `isAdmin` before showing delete button
- **UX Safety**: Delete is irreversible - confirmation is mandatory
- **Navigation**: Use `equipment.tab` to navigate back after deletion (e.g., `/navy`, `/air-force`)
- **Error Handling**: Wrap Supabase call in try-catch, log errors for debugging
- **State Management**: Reset `showDeleteConfirm` after deletion completes
- **Animation**: Use Framer Motion's `<motion.div>` for modal appearance
- **Styling**: Red colors (`bg-red-500`, `hover:bg-red-600`) for danger indication

Please start implementation!
```

## Tips for Writing Good Tasks

1. **Start with WHY** - Context helps agents make better decisions
2. **Break it down** - Numbered feature lists are easier to follow
3. **Be visual** - Describe UI components and their behavior
4. **Provide code examples** - Show expected patterns when helpful
5. **Think about edge cases** - What if X happens? What about Y?
6. **Reference existing code** - Point to similar implementations in the codebase
7. **Set quality standards** - Mention code style, testing requirements, etc.
