#ModelBinder Usage API

The ModelBinders are used by the higher layer application that is specific to the platform ( WinForm , WPF , UWP , Android , iOS , MacOS .. ) so the following code is pseudocode to simulate interface updates .

*Note:*
**When you write the interface update actions you need not worry of the calling thread ( *accessed from a thread other than the thread it was created on* [ is familiar to you ? ] ) .. All actions defined as described below are performed on the correct thread depending on the platform you're using.**

### UI Reactions
The interface layer must use the ModelBinder layer components to update the UI .
To do this will have to retrieve the instance of  ModelBinder/s required for the managed interface portion.
*For Windows Forms see the special Usage at the bottom of this page.*

	public class TopLayer : PlatformView
	{
	    private MyCustomModelBinder _modelBinder;
	
	    public TopLayer ()
	    {
	      this._modelBinder = new MyCustomModelBinder(); // better usage with IOC container
	    }
	}

### Add UI Reaction on property
For each property that involves the interface can define a set of actions .

	this._modelBinder.Binder.AddAction<MyCustomModelBinder>(b => b.IsBusy, () =>
	   {
	       this.MyLabel.Background = this._modelBinder.IsBusy ? RED : TRASPARENT;
	       this.MyButton.IsEnabled = !this._modelBinder.IsBusy;
	
	       this.MyLoader.IsVisible = this._modelBinder.IsBusy; 
	   });

### Add UI Reaction on collection
Using *AddActionOnCollection* we can define the actions to run when:

 - *The collection is edited (Add/Remove/AddRange..)*
 - *A property of an element inside the collection is changed (only if the element implement IMvbPropertyChanged)*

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

Sometimes it is necessary to synchronize the ModelBinder with the view.
It is possible to run the actions related to a property with :


	//MANUAL RUN FOR FIRST ASSIGNMENT
	this._myBinder.Binder.Run<MyModelBinders>(b => b.MyProperty);

This will run every action registered on *MyProperty* property


###Use MvbAction

To allow the user interface to answer MvbAction simply :

	//MvbAction
	this._myBinder.OnBinderError.Add(ex =>
	{
	    this.ErrorLabel.Text = $"Oh no! We got an error! Message: {ex.Message}";
	});

###Consume from Windows Forms
Mvb expose an extension method on ISynchronizeInvoke objects (Windows Forms UI controls) for modify them from the correct thread.

	this.WinFormButton.MvbInvoke(button =>
                {
                    button.Enabled = false;
                    button.Background = RED;
                });
