# Navigazione tra pagine, tutte le finestre iniziano con n_

La navigazione nelle app può essere fatta con le windows o ha quanto ho capito con il modello shell che è stato/verrà integrato.

Per il momento proviamo la navigazione tra pagine standard/base

## Finestre

- n_Navigazione per lanciare i test come punto iniziale
- n_PrimaFinestra come prima finestra di navigazione (metodo base)
- n_SecondaFinestra come seconda finestra di navigazione  (metodo base)

## NavigationPage
La navigazione con NavigationPage consiste nell'attribuire alla main page una finestra di tipo NavigationPage. Dopo di che l'applicazione mostra il pulsante indietro. La navigazione può comunque essere realizzata manualmente (ex : await Variables.nv.PopAsync();	).


## Shell

L'aggiunta della shell è stata fatta partendo dall'esempio di  [ballardchalmers](https://ballardchalmers.com/2022/02/09/net-maui-deep-dive-part-two-building-our-maui-app/)
che include anche concetti di Model-View-ViewModel [(MVVM)](https://docs.microsoft.com/it-it/xamarin/xamarin-forms/xaml/xaml-basics/data-bindings-to-mvvm)

La navigazione avviene tra routes, come indicato nella presentazione della [shell](https://devblogs.microsoft.com/dotnet/announcing-net-maui-preview-12/)

Le funzionalità della shell sono equivalenti a quelle di Xamarin è possibile usare come riferimento [Xaminals](https://docs.microsoft.com/en-us/samples/xamarin/xamarin-forms-samples/userinterface-xaminals/)

## Da fare
 
- Utilizzo delle rotte per navigare dentro la shell

## Pezzi di codice 

 
var window = Application.Current.Windows.FirstOrDefault(w => w.Page  is n_PrimaFinestra);  
 
private void OnApriPrima(object sender, EventArgs e)  
	{   
		var secondaNavigazione = new Window  
		{  
			Page = new n_SecondaFinestra()  
		};  
		Application.Current.OpenWindow(secondaNavigazione);  
	}  
 

private void OnIndietroFinestra(object sender, EventArgs e)  
	{  
		var window = this.GetParentWindow();  
		if (window is not null)  
			Application.Current.CloseWindow(window);  
	}  


## Esempi 

Gli esempi vengono in parte da 
https://michaelridland.com/net-maui/exploring-multi-window-apps-in-net-maui-preview-11/




Application.Current.Windows.FirstOrDefault(w => w.Page  is n_PrimaFinestra);
