#ModelBinder Usage API

I ModelBinders sono utilizzati dallo strato applicativo più alto che è specifico per piattaforma (WinForm, WPF, UWP, Android, iOS, MacOs..) quindi il codice seguente è pseudocodice per simulare aggiornamenti di interfaccia.

*Nota bene:*
**Quando scrivi azioni di aggiornamento di interfaccia non devi preoccuparti del thread chiamante (*accessed from a thread other than the thread it was created on* [vi è familiare?]).. tutte le azioni definite come descritto qui sotto vengono eseguite sul thread corretto a seconda della piattaforma che state utilizzando.**

### UI Reactions
Lo strato di interfaccia dovrà utilizzare i componenti dello strato ModelBinder per aggiornare la UI.
Per fare questo dovrà recuperare l'istanza del (o dei) ModelBinder necessari per la porzione di interfaccia gestita.

	public class TopLayer : PlatformView
	{
	    private MyCustomModelBinder _modelBinder;
	
	    public TopLayer ()
	    {
	      this._modelBinder = new MyCustomModelBinder(); // better usage with IOC container
	    }
	}

### Add UI Reaction on property
Per ogni proprietà che coinvolge l'interfaccia possiamo definire una serie di azioni.

	this._modelBinder.Binder.AddAction<MyCustomModelBinder>(b => b.IsBusy, () =>
	   {
	       this.MyLabel.Background = this._modelBinder.IsBusy ? RED : TRASPARENT;
	       this.MyButton.IsEnabled = !this._modelBinder.IsBusy;
	
	       this.MyLoader.IsVisible = this._modelBinder.IsBusy; 
	   });

### Add UI Reaction on collection
Per ogni proprietà che coinvolge l'interfaccia possiamo definire una serie di azioni.
Utilizzando *AddActionOnCollection* possiamo definire le azioni da eseguire quando:

 - *La collezione viene modificata (Add/Remove/AddRange..)*
 - *Una proprietà di un elemento all'interno della collezione viene modificato (solo se l'elemento implemente IMvbPropertyChanged)*

		//Actions for 'MyMvbCollection'
		this._modelBinder.Binder.AddActionForCollection<MyCustomModelBinder>(b => b.MyMvbCollection, args =>
		   {
		       //Notify on add,remove,reset  
		       if (args.MvbUpdateAction == MvbUpdateAction.CollectionChanged)
		       {
		           switch (args.NotifyCollectionChangedEventArgs.Action)
		           {
		               case NotifyCollectionChangedAction.Add:
		                   foreach (var newItem in args.NotifyCollectionChangedEventArgs.NewItems)
		                       this.MyUiListView.Items.Add(new UiRow(((MyModel)newItem).Name));
		                   this.MyButton.Visibility = HIDDEN;
		                   break;
		               case NotifyCollectionChangedAction.Remove:
		               case NotifyCollectionChangedAction.Replace:
		               case NotifyCollectionChangedAction.Move:
		                   break;
		               case NotifyCollectionChangedAction.Reset:
		                   this.ContactsListView.Items.Clear();
		                   break;
		               default:
		                   throw new ArgumentOutOfRangeException();
		           }
		       }
		       else
		       //Fired only if T is of mvbcollection is of MvbBindable 
		       //Notify when a property of T change (with index, propertyname,oldvalue,newvalue)
		       if (args.MvbUpdateAction == MvbUpdateAction.ItemChanged)
		       {
		           var uiElement = (UiRow)this.MyUiListView.Items[args.MvbCollectionItemChanged.Index];
		
		           if (args.MvbCollectionItemChanged.PropertyName == "Foo")
		               uiElement.Content = args.MvbCollectionItemChanged.NewValue;                  
		           
		       }
		   });


### Manually run
A volte è necessario sincronizzare il ModelBinder con la vista.
E' possibile esplicitare le azioni collegate ad una proprietà con:


	//MANUAL RUN FOR FIRST ASSIGNMENT
	this._myBinder.Binder.Run<MyModelBinders>(b => b.MyProperty);

This will run every action registered on *MyProperty* property


###Use MvbAction
Per permettere all'interfaccia utente di rispondere a MvbAction è sufficiente:

	//MvbAction
	this._myBinder.OnBinderError.Add(ex =>
	{
	    this.ErrorLabel.Text = $"Oh no! We got an error! Message: {ex.Message}";
	});


