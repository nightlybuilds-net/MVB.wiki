#ModelBinder Creation API

###*Create a ModelBinder*

Il componente ModelBinder deve estendere il tipo *Mvb.Core.Base.MvbBase*
Come ultima istruzione all'interno del costruttore chiamare base.InitBinder();

	public class HelloWorldModelBinder: MvbBase 
	{
		public HelloWorldModelBinder()
		{
			//your custom init
			base.InitBinder();
		}
	}


###*Create Properties*

Le proprietà pubbliche devono essere definite come quando si implementa INotifyPropertyChanged.

	public class HelloWorldModelBinder: MvbBase 
		{
			public HelloWorldModelBinder()
				{
					//your custom init
					base.InitBinder();
				}
			
			private bool _isBusy;			
			public bool IsBusy
			   {
			       get { return this._isBusy; }
			       set { this.SetProperty(ref this._isBusy, value); }
			   }
		}

###*Add Collection*

Le collezioni pubbliche debbpono essere di tipo *Mvb.Core.Components.MvbCollection.*
Maggiori informazioni su *MvbCollection* possono essere trovate QUI.

	public class HelloWorldModelBinder: MvbBase 
		{
			public HelloWorldModelBinder()
				{
					//your custom init
					this.Names= new MvbCollection<string>();
					base.InitBinder();
				}
			
			private bool _isBusy;			
			public bool IsBusy
			   {
			       get { return this._isBusy; }
			       set { this.SetProperty(ref this._isBusy, value); }
			   }
			   
			private MvbCollection<string> _names;			
			public MvbCollection<string> Names
			{
				get { return this._contacts; }
				set { this.SetProperty(ref this._contacts, value); }
			}
		}

###*Input*

I metodi di input sono prevalentemente *void* e possono essere *fire & forget*.

	public class HelloWorldModelBinder: MvbBase 
		{
			public HelloWorldModelBinder()
				{
					//your custom init
					this.Names= new MvbCollection<string>();
					base.InitBinder();
				}
			
			private bool _isBusy;			
			public bool IsBusy
			   {
			       get { return this._isBusy; }
			       set { this.SetProperty(ref this._isBusy, value); }
			   }
			
			private string _outPut;			
			public string OutPut
			   {
			       get { return this._outPut; }
			       set { this.SetProperty(ref this._outPut, value); }
			   }
			   
			private MvbCollection<string> _names;			
			public MvbCollection<string> Names
			{
				get { return this._contacts; }
				set { this.SetProperty(ref this._contacts, value); }
			}


			public void SayHelloTo(string foo)
			{
				Task.Run(()=>
				{
					this.IsBusy  =true;
					await Task.Delay(1500);
					this.OutPut = $"Hi {foo}!!!";
					this.IsBusy  =false;
				}).ConfigureAwait(false);
			}
		}

###*Interact between ModelBinder*

Un ModelBinder può comunicare con gli altri esclusivamente attraverso l'helper Publisher/Subscriber *MvbMessenger*.
More info HERE.

	public class HelloWorldModelBinder: MvbBase 
		{
			public HelloWorldModelBinder()
				{
					//your custom init
					this.Names= new MvbCollection<string>();
					base.InitBinder();
				}
			
			private bool _isBusy;			
			public bool IsBusy
			   {
			       get { return this._isBusy; }
			       set { this.SetProperty(ref this._isBusy, value); }
			   }
			
			private string _outPut;			
			public string OutPut
			   {
			       get { return this._outPut; }
			       set { this.SetProperty(ref this._outPut, value); }
			   }
			   
			private MvbCollection<string> _names;			
			public MvbCollection<string> Names
			{
				get { return this._contacts; }
				set { this.SetProperty(ref this._contacts, value); }
			}


			public void SayHelloTo(string foo)
			{
				Task.Run(()=>
				{
					this.IsBusy  =true;
					await Task.Delay(1500);
					this.OutPut = $"Hi {foo}!!!";
					//Notify i do my work to other ModelBinders
					MvbMessenger.Send(this, "sayHelloDone", this.OutPut);
					this.IsBusy  =false;
				}).ConfigureAwait(false);
			}
		}


###*Expose MvbAction to top layers*

Per notificare propri eventi/errori un ModelBinder può utilizzare l'oggetto *MvbAction*.
More info HERE.

	public class HelloWorldModelBinder: MvbBase 
		{
			public MvbActions OnJobDone;
			public MvbActions<Exception> OnModelBinderError;
			
			public HelloWorldModelBinder()
				{
					//your custom init
					this.OnJobDone= new MvbActions<bool>();
					this.OnModelBinderError= new MvbActions<Exception>();
					this.Names= new MvbCollection<string>();
					base.InitBinder();
				}
			
			private bool _isBusy;			
			public bool IsBusy
			   {
			       get { return this._isBusy; }
			       set { this.SetProperty(ref this._isBusy, value); }
			   }
			
			private string _outPut;			
			public string OutPut
			   {
			       get { return this._outPut; }
			       set { this.SetProperty(ref this._outPut, value); }
			   }
			   
			private MvbCollection<string> _names;			
			public MvbCollection<string> Names
			{
				get { return this._contacts; }
				set { this.SetProperty(ref this._contacts, value); }
			}


			public void SayHelloTo(string foo)
			{
				Task.Run(()=>
				{
					this.IsBusy  =true;
					try
					{
						await Task.Delay(1500);
						this.OutPut = $"Hi {foo}!!!";
						//Notify i do my work to other ModelBinders
						MvbMessenger.Send(this, "sayHelloDone", this.OutPut);
						//Notify for topLayers
						this.OnJobDone.Invoke();
						this.IsBusy  =false;
					}
					catch (Exception ex)
					{
						MvbMessenger.Send(this,"sayHelloError");
						this.OnModelBinderError(ex);
					}
					finally
					{
						this.IsBusy = false;
					}
					
				}).ConfigureAwait(false);
			}
		}


###*Suggestion*

This layer is a perfect place for *Dependency Injection*!
More info HERE.

	public class HelloWorldModelBinder: MvbBase 
		{
			private readonly IHelloService _helloService;
			public MvbActions OnJobDone;
			public MvbActions<Exception> OnModelBinderError;
			
			public HelloWorldModelBinder(IHelloService helloService)
				{
					//your custom init
					this._helloService = helloService;
					this.OnJobDone= new MvbActions<bool>();
					this.OnModelBinderError= new MvbActions<Exception>();
					this.Names= new MvbCollection<string>();
					base.InitBinder();
				}
			
			private bool _isBusy;			
			public bool IsBusy
			   {
			       get { return this._isBusy; }
			       set { this.SetProperty(ref this._isBusy, value); }
			   }
			
			private string _outPut;			
			public string OutPut
			   {
			       get { return this._outPut; }
			       set { this.SetProperty(ref this._outPut, value); }
			   }
			   
			private MvbCollection<string> _names;			
			public MvbCollection<string> Names
			{
				get { return this._contacts; }
				set { this.SetProperty(ref this._contacts, value); }
			}


			public void SayHelloTo(string foo)
			{
				Task.Run(()=>
				{
					this.IsBusy  =true;
					try
					{
						await Task.Delay(1500);
						this.OutPut = this._helloService.CreateText(foo);
						//Notify i do my work to other ModelBinders
						MvbMessenger.Send(this, "sayHelloDone", this.OutPut);
						//Notify for topLayers
						this.OnJobDone.Invoke();
						this.IsBusy  =false;
					}
					catch (Exception ex)
					{
						MvbMessenger.Send(this,"sayHelloError");
						this.OnModelBinderError(ex);
					}
					finally
					{
						this.IsBusy = false;
					}
					
				}).ConfigureAwait(false);
			}
		}

