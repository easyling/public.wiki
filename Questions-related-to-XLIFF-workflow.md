> **Q: I have already imported the translation via XLIFF to a website, and I need to make some changes. I'd like to do it in my CAT, but I'm not sure how this is handled by Easyling.**

> **a) Will re-importing the updated XLIFF overwrite existing translations?**  
> **b) Will I be charged for importing unchanged segments as well?**  
> **c) Alternatively, if I do the update in the online editor, can I import the changes to my CAT?**

a) Re-importing an XLIFF will overwrite only the segments where the translation is different from the one that is already available.  
b) If the translation is not changed (or import fails for some reason) for a segment, no writing operation is done on database - and as such, no charges will apply.  
c) If you use a translation memory for your project (please note that a TM is not created by default!), you can populate it from the uploaded XLIFF. Creating a TM gives you a filtering possibility - so you can choose to export only selected segments from the TM in the standard TMX format, so that you could import it into your CAT to update your TM there.  
  
> **Q: When I'm importing an XLIFF, can I set all the added translation to Confirmed, so that they automatically are ready for the proofreading stem?**

A: Yes. To achieve this, please check the 'Set workflow status to Translated-CONFIRMED on imported segments' option on the XLIFF import dialog. This setting will apply to the current import, and will not affect previously imported segments.


> **Q: Is it possible to revert an import? The XLIFF import seems to have overwritten some edits made in the online editor.**

A: Unfortunately it is not possible. If you know what segments are affected, you can restore any previous version of the segment in the online editor. You can list all stored versions by clicking 'History'. As history is stored on segment basis, you only need to restore the affected segments.