TouchEffects has a property Color that will add a Native animation with the Color you want, 

     xmlns:freakyEffects="clr-namespace:Maui.FreakyEffects.TouchEffects;assembly=Maui.FreakyEffects"
     
     <Image
     .
     .
     .
     .
     freakyEffects:TouchEffect.Color="Green"/>

In case it does not work on a control then wrap it in a ContentView:

     <ContentView
      freakyEffects:TouchEffect.Color="Green">  
        <Border
         .
         .
         .
         />
      </ContentView>


Known issues or conditions where it might not work:
- Effect does not work on Border and Frame (Has weird behavior)
- Effect may not work in views with other gestures and effects like Button, Slider, Picker, Entry, Editor, etc.
- Effect may not work correctly with standard gestures in Xamarin.Forms. If you need some gestures with touch effects, use not GestureRecognizer, but Commands in this Library.