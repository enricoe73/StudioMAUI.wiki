# Navigazione tra pagine, tutte le finestre iniziano con n_

La navigazione nelle app può essere fatta con le windows o ha quanto ho capito con il modello shell che è stato/verrà integrato.

Per il momento proviamo la navigazione tra pagine standard/base

## Finestre

- n_Navigazione per lanciare i test come punto iniziale
- n_PrimaFinestra come prima finestra di navigazione (metodo base)
- n_SecondaFinestra come seconda finestra di navigazione  (metodo base)

## NavigationPage
La navigazione con NavigationPage consiste nell'attribuire alla main page una finestra di tipo NavigationPage. Dopo di che l'applicazione mostra il pulsante indietro. La navigazione può comunque essere realizzata manualmente (ex : await Variables.nv.PopAsync();	).

## Da fare
 
- Navigazione con Shell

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
