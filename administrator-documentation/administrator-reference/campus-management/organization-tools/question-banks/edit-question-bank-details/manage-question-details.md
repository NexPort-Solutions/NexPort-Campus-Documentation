---
description: Add, edit, reorder, disable, or re-enable questions in a question bank.
---

# Manage Question Details

[Open the question bank](README.md) and select **Questions**. Use **Search Terms** or **Filter** to find a question.

![Questions tab with Filter, Search Terms, Add, Display Order, and question row actions](../../../../../../assets/question-bank-editing/question-bank-questions.jpg)

## Add a Question

Select **Add** to open the **Edit Question** tab. Enter a **Question Id** using your organization’s identifier, then enter a **Question Title**. [Complete the question fields](#question-fields) and select **Save**.

## Edit an Existing Question <a href="#modify" id="modify"></a>

Select **Edit**, the pencil button on the question’s row. Update the [question fields](#question-fields) on the **Edit Question** tab.

- **Save** saves your changes and returns you to **Questions**.
- **Apply** saves your changes and keeps the editor open.
- **Cancel** closes the editor without saving pending changes.

### Question Fields

Choose a **Question Type** and enter the prompt in **Question Text**. Use **Show question** to control whether the main prompt appears.

![Edit Question tab showing the identifier, title, type, order settings, and question text](../../../../../../assets/question-bank-editing/question-bank-edit-question.jpg)

- For **Single Select** or **Multi-Select**, select **New Option** to add an answer choice. Enter an option ID and the answer text, mark the correct choice or choices, and add feedback if needed. To delete an answer choice, use **Remove**.
- For **Five Point Scale**, review the built-in response choices in the scale preview.
- Use **Option order** to present answer choices as **Ordered** or **Random**. To move the question itself, use **Display Order** on the **Questions** tab.

To collect a written response, turn on **Show open-ended prompt** and enter **Open-ended Question Text**. Turn on **Require open-ended response** if learners must answer the prompt.

![Open-ended question text editor and the Save, Apply, and Cancel buttons](../../../../../../assets/question-bank-editing/question-bank-edit-save-controls.jpg)

## Change the Display Order

On the **Questions** tab, use the **Display Order** column.

- **Enter a number.** Edit the display-order value, then press **Enter** or leave the field to save. Press **Escape** while the field is active to cancel an unsaved edit.
- **Drag the question.** Use the reorder handle beside the number to drag the row to its new position.
- **Use the keyboard or menu.** Focus the reorder handle and press **Up Arrow** or **Down Arrow**. Select the handle or press **Enter** to open **Move to top**, **Move up**, **Move down**, and **Move to bottom**.

![Reorder handle with the four move commands open](../../../../../../assets/question-bank-editing/question-bank-reorder-menu.jpg)

**Move up** and **Move down** use the bank’s order. Clear any search or filter if you want to see the questions around the one you moved.

When you swap the last two questions, they trade their existing display-order values. For example, when the last two values are 20 and 30, the question that moves up gets 20 and the question that moves down gets 30. The new order persists when you reopen the bank.

### If the Order Changed While You Were Editing

If another editor changes the order first, Campus tells you that your change wasn’t saved and refreshes the list. Review the updated order and repeat your move if needed.

If Campus cannot refresh the list, select **Refresh questions**. Review the updated order before trying again.

![Question order warning above the refreshed list, with the saved display-order values visible](../../../../../../assets/question-bank-editing/question-bank-order-conflict.jpg)

## Disable or Re-enable a Question <a href="#delete" id="delete"></a>

- To make a question unavailable, select **Disable** on its row and confirm.
- To make the question available again, choose **Show Only Disabled Questions** in **Filter**. Select **Enable** on the question’s row and confirm.
