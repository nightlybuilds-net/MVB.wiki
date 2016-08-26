#API Summary

##*MvbBase API.*

	public MvBinder Binder { get; private set; }
	protected void InitBinder();

##*MvBinder API*


	public void AddAction(string id, Action action);
	public void AddAction<TSource>(Expression<Func<TSource, object>> property, Action action)
	public void AddActionForCollection<TSource>(Expression<Func<TSource, object>> property,
            Action<MvbCollectionUpdateArgs> action)
	public void AddActionForCollection(string propertyName, Action<MvbCollectionUpdateArgs> action);
	
        public void Run<TSource>(Expression<Func<TSource, object>> property);
        public void Run(string property);
        public void RunCollection<TSource>(Expression<Func<TSource, object>> property, MvbCollectionUpdateArgs args);
        public void RunCollection(string property, MvbCollectionUpdateArgs args);


##*MvbActions*

	public void AddAction(Action action)
    public void Invoke()

##*MvbActions`<`T`> `*

	public void AddAction<T>(Action<T> action)
    public void Invoke(T args)

##*MvbCollection`<`T`> `*

    public void AddRange(IEnumerable<T> range);
    public void Reset(IEnumerable<T> range);

##*MvbMessenger*

	public void Send<TSender, TArgs>(TSender sender, string message, TArgs args);
	public void Send<TSender>(TSender sender, string message);
	public void Subscribe<TSender, TArgs>(object subscriber, string message, Action<TSender, TArgs> callback, TSender source = null);
	public void Subscribe<TSender>(object subscriber, string message, Action<TSender> callback, TSender source = null);
	public void Unsubscribe<TSender, TArgs>(object subscriber, string message);
	public void Unsubscribe<TSender>(object subscriber, string message);
	public void Reset();

##*UiRunnerDispenser*

	public static void RegisterRunner(Func<IUiRunner> theRunner);

#**Args**

##*MvbPropertyChanged*

	public string PropertyName { get; }
	public object OldValue { get; }
	public object NewValue { get; }

##*MvbCollectionItemChanged : MvbPropertyChanged*

	public int Index { get; }

##*MvbCollectionUpdateArgs*

	public MvbUpdateAction MvbUpdateAction { get; set; }
	public NotifyCollectionChangedEventArgs NotifyCollectionChangedEventArgs { get; set; }
	public MvbCollectionItemChanged MvbCollectionItemChanged { get; set; }









   




