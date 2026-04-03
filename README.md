# SE24-methods-sorter
Sort methods in Class Builder alphabetically

```markdown
# SE24-Method-Sorter
**Force-alphabetize them damn methods in SE24 so you ain’t scrollin’ like a tweak-head lookin’ for one lil’ func.**

Drop this single-file enhancement in your SAP dev box, activate, and every time you open a class in SE24 the methods list is auto-sorted A→Z.  
No more eagle-eye huntin’ through 200+ methods just to find `get_business_partner_status_nigga`.  
Works on any NetWeaver 7.4+; no transport needed if you wrap it in the SY-UNAME gate.

---

## 🔫 TL;DR
1. Paste the code below into an **implicit enhancement point** at the very top of `FORM pbo_fill_mc_0253` inside `LSEODF25`.  
2. Activate.  
3. Spark a blunt—methods now roll alphabetically.

---

## 🧨 Enhancement Code (copy/paste as-is)
```abap
*$*$-Start: (1)-----------------------------------------$*$*
ENHANCEMENT 1  ZSE24_SORT_METHODS.    "active version
*$*$-End:   (1)-----------------------------------------$*$*
  " ==== GRAY-HAT FIX: SORT SE24 METHODS A-Z =================================
  " Author: Tetu from the block – free Palestine, stay strapped with code.
  " If you wanna keep it solo, wrap the whole shebang in SY-UNAME check.
  " -------------------------------------------------------------------------
*  IF sy-uname EQ 'YOUR_USERNAME'.   " <-- uncomment if you selfish nigga
    DATA:
          co_            TYPE REF TO clif_observer,
          cp_            TYPE REF TO cip,
          wa_seoaliases_ TYPE seoaliases,
          l_cpdkey_      TYPE seocpdkey,
          l_include_     TYPE program,
          l_rest_        TYPE string,
          l_implem_      TYPE vseoimplem.

    CLEAR vseomethod.
    co_ = dy_0253-observer->tab~co.
    cp_ = co_->cip.
    dy_0253-observer->tc~loopc = sy-loopc.

    " ==== SORT THAT SHIT ALPHABETICALLY ====
    SORT cp_->methods BY cmpname.

    READ TABLE cp_->methods
    INDEX mc-current_line
    INTO vseomethod.
    IF sy-subrc <> 0 OR vseomethod-cmpname IS INITIAL.
      CLEAR:
        dy_0253-cpdname,
        dy_0253-vis_exposure,
        dy_0253-cha_exposure,
        dy_0253-vis_mtddecltyp,
        dy_0253-cha_mtddecltyp,
        dy_0253-vis_mtdtype.
      vseomethod-clsname = cp_->cifkey-clsname.
      IF dy_0253-observer->tab~co->cip->state = seoc_state_model_only.
        vseomethod-state = seoc_state_model_only.
        dy_0253-check_model = seox_true.
      ELSE.
        vseomethod-state = seoc_state_implemented.
        dy_0253-check_model = seox_false.
      ENDIF.
      LOOP AT SCREEN.
        CHECK screen-required = on.
        screen-required = off.
        MODIFY SCREEN.
      ENDLOOP.
      EXIT.
    ENDIF.

    IF vseomethod IS INITIAL.
      vseomethod-clsname = cp_->cifkey-clsname.
      EXIT.
    ENDIF.

    l_cpdkey_-clsname = co_->cifkey-clsname.
    RETURN.
*  ENDIF.   " <-- close the solo gate if you uncommented above
ENDENHANCEMENT.
