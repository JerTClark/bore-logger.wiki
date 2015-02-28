bisonFormButtonPanel
====================
(a directive)

Shows an ionList (type="list inset") with a single ionItem containing two buttons: a "top" button and a "bottom" button.
*It is restricted to use as an element and cannot be used as a container.*

**The Directive's Top Button**

The top button can be disabled via a bisonDisableSubmit attribute (useful if a part of client-side form validation). This button will trigger an $ionicModal (see, "Setting up the ionicModal").

**The Directive's Bottom Button**

The bottom button is only shown should the bisonBottomButtonText attribute be supplied. This button, if used, is always enabled (to provide the user with a certain optional task that should always be available, like "Cancel").

**Setting Up the $ionicModal**

The ngClick of the directive's top button will show a "slide-in-up" animated $ionicModal. This modal can be configured (it's title, layout, etc.) via the bisonFormButtonPanel's isolate scope one-way ("@"), two-way ("="), and parent scope function ("&") attributes, all of which can be found in the documentation. The modal also has access to $ionicPopup, allowing the use of a popup (currently only the title and subtitle are customizable) that features an input element, "Cancel" button, and a "Record" button. The "Record" button has access to a callback provided via a parent scope function ("&") attribute.

**API (Attributes)**

**=bisonFormController**

This is used in the directive to disable the top button via ngDisabled=bisonFormController.$invalid. This obviously implies that in order to enable/ disable the top button, the directive should be a part of a form, and that form's controller set as this attribute's value. However, to fool the directive, simply pass an object like this:
	**bison-form-controller="{$invalid:false}"**
and the top button will always be enabled.

**=bisonDisableSubmit**

**OBSOLETE and to be removed.** Not used any more. See bisonFormController for how to manage the directive's top button being enabled and disabled.

**&bisonSubmit**

This parent scope function is called immediately when the directive's top button is clicked, just prior to the $ionicModal being shown.

**&bisonOnCancel**

A parent scope function that handes the click of the directive's bottom button. There is nothing preventing this function doing anything else. For example, if the @bisonBottomButtonText attribute's value is "Send," this must be the parent scope function that handle's the "Send" button click. It is so named for its intended purpose of cancelling the form entry for which this directive is intended.

**@bisonTopButtonText**

The text for the directive's top button. In every case, this value should be supplied.

**@bisonBottomButtonText**

The text for the directive's bottom button. If this value is not supplied, the bottom button will not be shown, letting the directive accomodate single-button uses.

**@bisonModalTemplate**

(used in the $ionicModal)
The template for the $ionicModal. This directive's controller function enable's use of $scope models such as bisonModalTitle, bisonModalDescription, bisonModalType, bisonModalValues, bisonModalButtonText, bisonBottomModalButtonText, bisonModalOnClose, as well as the ability to fade and fadeToggle any element with the class of "bisonHide" by $scope methods toggleContent() and fadeContent() (useful to maximize display available).
The $ionicPopup can only be triggered from the modal template, so if you want to use it, be sure to include an ngClick pointing to the $scope method popup(). This is to leave the directives buttons available for other purposes if need be.

**@bisonModalTitle**

(used in the $ionicModal)
Easy-to-reference value helps keep track of and display a title for the modal. This value is set to $scope.modal.title in the directive's controller function and can be accessed in the bisonModalTemplate as {{modal.title}} or ngBind="modal.title". Optional.

**@bisonModalDescription**

(used in the $ionicModal)
An optional attribute that can be used in the bisonModalTemplate for the purpose of displaying a string somewhere. Again, entirely optional, especially since the bisonModalTemplate doesn't rely on this whatsoever. Useful for the purpose of reusing a template in some cases.

**@bisonModalType**

(used in the $ionicModal)
Like bisonModalDescription, strictly an optional attribute provided to give another useable $scope property that can be bound in the bisonModalTemplate. Useful for simple, one-word categorical/ classification values where multiple types of modals might be needed.

**&bisonModalValues**

(used in the $ionicModal)
This should be an Array or an Object type collection of values one might implement using an ngRepeat inside of their bisonModalTemplate. Since it's usefulness, like other modal attributes, depends on whether or not it exists in the bisonModalTemplate or not, it is optional. NOTE: This attribute receives its values from a function that returns them, but is access from the $scope as modal.values.

**@bisonModalButtonText**
and **@bisonModalBottomButtonText**

(used in the $ionicModal)
Both of these values are accessible via $scope properties modal.buttonText and modal.bottomButtonText and for the purpose of keeping things organized in the bisonModalTemplate. Strictly optional.

**&bisonModalOnClick**

(used in the $ionicModal)
An optional parent scope function one could implement inside of their bisonModalTemplate. It can be referenced via the $scope property modal.onClick.

**@bisonPopupTitle**
and **@bisonPopupSubtitle**

Two of the configurable attributes of the $ionicPopup that can be called from the bisonModalTemplate. They are optional and serve as the popup's title and subtitle, respectively.

**@bisonPopupPlaceholder**

Let's you provide a placeholder for the input element of the $ionicPopup. It's highly recommended to provide this if the $ionicPopup is going to be used from within the bisonModalTemplate.

Example:

    <bison-form-button-panel bison-form-controller="bisonGenInfoForm"
                                     bison-modal-values="getModalValues()"
                                     bison-submit="submitGeneralInfo()"
                                     bison-modal-title="Locates"
                                     bison-top-button-text="Locates"
                                     bison-bottom-button-text="Cancel"
                                     bison-modal-button-text="Record"
                                     bison-bottom-modal-button-text="Crossing"
                                     bison-modal-description="This list confirms your entries so far"
                                     bison-modal-type="{{typeHeader}}"
                                     bison-modal-template="locates-modal.html"
                                     bison-modal-on-click="recordLocate(value)"
                                     bison-on-cancel="onCancel()"
                                     bison-popup-title="Crossing"
                                     bison-popup-subtitle="Enter utility or natural crossing"
                                     bison-popup-placeholder="Crossing"></bison-form-button-panel>

And an example modal template (locates-modal.html as used above):

    <ion-modal-view>
    <ion-header-bar class="bar-assertive bar-header" align-title="left">
        <h1 class="title bison-modal-title">{{modal.title}}</h1>
        <button class="button" ng-click="closeModal()">
            <i class="ion ion-android-arrow-back"></i>
        </button>
    </ion-header-bar>
    <ion-content class="content has-header" has-bouncing="false" padding="true">
        <ion-list type="card" ng-click="toggleContent()">
            <ion-item>
                <p id="Type-modal-header" class="bison-handwriting-xlarge">Bore {{modal.type}}</p>
            </ion-item>
        </ion-list>
        <ion-list type="list-inset" id="content">
            <ion-item ng-repeat="value in modal.values">
                <p id="{{value.title}}-modal-header">{{value.title}}: <b>{{value.value}}</b></p>
            </ion-item>
        </ion-list>
        <ion-list delegate-handle="locates" type="card">
            <ion-item>
                <div class="bison-border-gray bison-border-input bison-top-and-bottom-margin">
                <label class="item-input item-floating-label">
                    <span class="input-label bison-floating-label">feet</span>
                    <input type="text"
                           name="feet"
                           id="feet"
                           class="bison-input-field"
                           placeholder="feet">
                </label>
                </div>
                <div class="bison-border-gray bison-border-input bison-top-and-bottom-margin">
                <label class="item-input item-floating-label">
                    <span class="input-label bison-floating-label">inches</span>
                    <input type="text"
                           name="inches"
                           id="inches"
                           class="bison-input-field"
                           placeholder="inches">
                </label>
                </div>
                <button class="button button-full button-assertive bison-rough-text" ng-click="modal.onClick()">    
    {{modal.buttonText}}</button>
                <button class="button button-full button-assertive bison-rough-text" ng-click="popup()">
    {{modal.bottomButtonText}}</button>
            </ion-item>
        </ion-list>
    </ion-content>
    </ion-modal-view>