# SE24-methods-sorter
Sort methods in Class Builder alphabetically

Drop this single-file enhancement in your SAP dev box, activate, and every time you open a class in SE24 the methods list is auto-sorted A→Z.  
No more eagle-eye huntin’ through 200+ methods just to find `get_business_partner_status`.  
Works on any NetWeaver 7.4+; no transport needed if you wrap it in the SY-UNAME gate.

---

## 🔫 TL;DR
1. Paste the code below into an **implicit enhancement point** at the very top of `FORM pbo_fill_mc_0253` inside `LSEODF25`.  
2. Activate.  
3. Blunt—methods now roll alphabetically.

---

## 🧨 Enhancement Code (copy/paste as-is)
```abap
*  IF sy-uname EQ 'YOUR_USERNAME'.   " <-- uncomment if you wanna gatekeep for you only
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
      SORT cp_->methods BY cmpname.
      READ TABLE cp_->methods
      INDEX mc-current_line
      INTO vseomethod.
      IF sy-subrc <> 0
      OR vseomethod-cmpname IS INITIAL.
        CLEAR:
        dy_0253-cpdname,
        dy_0253-vis_exposure,
        dy_0253-cha_exposure,
        dy_0253-vis_mtddecltyp,
        dy_0253-cha_mtddecltyp,
        dy_0253-vis_mtdtype.
        vseomethod-clsname = cp_->cifkey-clsname.
        IF dy_0253-observer->tab~co->cip->state
        = seoc_state_model_only.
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

* get original method info
      IF vseomethod-clsname NE co_->cifkey-clsname.
* disable input
        LOOP AT SCREEN.
          IF screen-input = on
          AND NOT screen-name = 'PUSH_DETAIL'.
            screen-input = off.
            MODIFY SCREEN.
          ENDIF.
        ENDLOOP.
        DATA cmpkey_ TYPE seocmpkey.
        cmpkey_ = vseomethod.


        PERFORM _02xx_component_by_inheritance
        USING co_ cmpkey_ 'DY_0253-CPDNAME'
        CHANGING dy_0253-cpdname vseomethod-exposure.

        l_cpdkey_-cpdname = dy_0253-cpdname.

*   Anzeige des Aliasnamen anstelle des Komponentennamens
        IF cb->program_state->settings-ali_disp = 'X'.
          LOOP AT cp_->aliases INTO wa_seoaliases_
          WHERE refclsname = vseomethod-clsname
          AND refcmpname = vseomethod-cmpname.
            dy_0253-cpdname = wa_seoaliases_-cmpname.
          ENDLOOP.
        ENDIF.
        IF cb->program_state->settings-group_inh = seox_true.
          IF dy_0253-cpdname CA '~'.
            dy_0253-cpdname = vseomethod-cmpname.
          ENDIF.
          IF vseomethod-mtddecltyp <> seod_decltyp_dummy.
            SHIFT dy_0253-cpdname RIGHT BY 2 PLACES.
          ENDIF.
        ENDIF.
      ELSE.
        CASE vseomethod-mtdtype.
          WHEN seoo_mtdtype_constructor
            OR seoo_mtdtype_destructor.
            LOOP AT SCREEN.
              IF screen-name = 'DY_0253-CHA_MTDDECLTYP'.
                screen-input = off.
                MODIFY SCREEN.
              ENDIF.
            ENDLOOP.
          WHEN seoo_mtdtype_get_method
            OR seoo_mtdtype_set_method.
            LOOP AT SCREEN.
              screen-input = off.
              MODIFY SCREEN.
            ENDLOOP.
        ENDCASE.
        dy_0253-cpdname = vseomethod-cmpname.
        dy_02xx-save_cmpname = vseomethod-cmpname.
        l_cpdkey_-cpdname = dy_0253-cpdname.
      ENDIF.
      IF cb->program_state->settings-group_inh = seox_true
      AND vseomethod-mtddecltyp = seod_decltyp_dummy.
        EXIT.
      ENDIF.
* set state info
      CLEAR dy_0253-check_model.
      CASE vseomethod-state.
        WHEN seoc_state_model_only.
          dy_0253-check_model = seox_true.
        WHEN OTHERS.
          dy_0253-check_model = seox_false.
      ENDCASE.
* set exposure info
      CASE vseomethod-exposure.
        WHEN seoc_exposure_public.
          dy_0253-cha_exposure = input_service=>public_cs.
          IF dy_0253-observer->action = seod_action_display.
            create_icon icon_led_green
            input_service=>public_cs
            dy_0253-vis_exposure.
          ENDIF.
        WHEN seoc_exposure_protected.
          dy_0253-cha_exposure = input_service=>protected_cs.
          IF dy_0253-observer->action = seod_action_display.
            create_icon icon_led_yellow
            input_service=>protected_cs
            dy_0253-vis_exposure.
          ENDIF.
        WHEN seoc_exposure_private.
          dy_0253-cha_exposure = input_service=>private_cs.
          IF dy_0253-observer->action = seod_action_display.
            create_icon icon_led_red
            input_service=>private_cs
            dy_0253-vis_exposure.
          ENDIF.
      ENDCASE.
* set declaration type info
      CASE vseomethod-mtddecltyp.
        WHEN seoo_mtddecltyp_method.
          dy_0253-cha_mtddecltyp = input_service=>method_cs.
          IF dy_0253-observer->action = seod_action_display.
            create_icon icon_oo_inst_method
            input_service=>method_cs
            dy_0253-vis_mtddecltyp.
          ENDIF.
        WHEN seoo_mtddecltyp_class_method.
          dy_0253-cha_mtddecltyp = input_service=>class_method_cs.
          IF dy_0253-observer->action = seod_action_display.
            create_icon icon_oo_class_method
            input_service=>class_method_cs
            dy_0253-vis_mtddecltyp.
          ENDIF.
      ENDCASE.
* set method type info
      CASE vseomethod-mtdtype.
        WHEN seoo_mtdtype_method.
          CLEAR dy_0253-vis_mtdtype.
        WHEN seoo_mtdtype_eventhandler.
          create_icon icon_workflow_wait_for_events
          input_service=>event_handler_cs
          dy_0253-vis_mtdtype.
        WHEN seoo_mtdtype_constructor.
          create_icon icon_tools
          input_service=>constructor_cs
          dy_0253-vis_mtdtype.
        WHEN seoo_mtdtype_destructor.
          create_icon icon_tools
          input_service=>destructor_cs
          dy_0253-vis_mtdtype.
        WHEN seoo_mtdtype_test_method.
          create_icon icon_test
          TEXT-tst
          dy_0253-vis_mtdtype.
        WHEN seoo_mtdtype_get_method.
          create_icon icon_parameter_result
          input_service=>get_method_cs
          dy_0253-vis_mtdtype.
        WHEN seoo_mtdtype_set_method.
          create_icon icon_parameter_import
          input_service=>set_method_cs
          dy_0253-vis_mtdtype.
      ENDCASE.

* ec: SFW Support ( fill_enhancement_name ).
      CLEAR enhclassimplementing.
      READ TABLE dy_0253-observer->tab~co->cip->it_enhimplementings WITH KEY
*                                        clsname = dy_0253-observer->tab~co->cifkey-clsname
      refclsname = vseomethod-clsname INTO enhclassimplementing.
      IF sy-subrc = 0.
        l_cpdkey_-clsname = enhclassimplementing-clsname.
        enhmeth_header-enhancement = enhclassimplementing-enhancement.
      ELSE.
        CLEAR enhintfcompri.
        READ TABLE dy_0253-observer->tab~co->cip->it_enhcomprisings WITH KEY
*                                         clsname = dy_0253-observer->tab~co->cifkey-clsname
        refclsname = vseomethod-clsname INTO enhintfcompri.
        IF sy-subrc = 0.
          enhmeth_header-enhancement = enhintfcompri-enhancement.
        ELSE.
          CLEAR enhmeth_header.
          READ TABLE dy_0253-observer->tab~co->cip->it_enhnewmethods
          WITH KEY clsname = vseomethod-clsname
          cmpname = vseomethod-cmpname
          INTO enhmeth_header.
        ENDIF.
      ENDIF.
      IF ( enhmeth_header-enhancement IS NOT INITIAL ) AND
      ( vseomethod-clsname NE co_->cifkey-clsname ).
        READ TABLE dy_0253-observer->tab~co->cip->implementings WITH KEY
        refclsname = vseomethod-clsname INTO l_implem_.
        IF sy-subrc = 0.
          l_cpdkey_-clsname = l_implem_-clsname.
        ENDIF.
        cl_oo_classname_service=>get_method_include(
          EXPORTING
            mtdkey            = l_cpdkey_
            with_enhancements = seox_true
          RECEIVING
            result            = l_include_
          EXCEPTIONS
            OTHERS            = 3 ).
        IF l_include_ IS NOT INITIAL AND l_include_+30(2) = 'EM'.
          IF l_include_ CS '='.
            SPLIT l_include_ AT '=' INTO enhmeth_header-enhancement l_rest_.
          ELSE.
            enhmeth_header-enhancement = l_include_(30).
          ENDIF.
        ENDIF.
      ENDIF.
      RETURN.
*  ENDIF.   " <-- close the solo gate if you uncommented above
