> **View Model** - модель представления связывает модель и представление через механизм привязки данных. Если в модели изменяются значения свойств, при реализации моделью интерфейса INotifyPropertyChanged автоматически идет изменение отображаемых данных в представлении, хотя напрямую модель и представление не связаны.

View Model также содержит логику по получению данных из модели, которые потом передаются в преставление. И также View Model определяет логику по обновлению данных в модели.

Поскольку элементы представления, т.е. визуальные компоненты типа кнопок, не используют события, то представление взаимодействует с VIew Model посредством команд.

*Пример*:

*Пользователь хочет сохранить введенные в текстовое поле данные*

-  Нажатие на кнопку $\to$ отправляет команду View Model
-  View Model уже получает данные $\to$ обновляет модель

> **Реализация**
> 
> При использовании этого паттерна, представление не реализует интерфейс **IView**. Представление должно иметь ссылку на источник данных `DataContext` которым в данном случае является View Model. Элементы представления связаны с `bind` с соответствующими свойствами и событиями View Model. В свою очередь, View Model реализует специальный интерфейс, которые используется для автоматического обновления элементов представления. Пример такого интерфейса в WPF может быть `INotifyProprtyChanged`.

Интерфейс `INotityPropertyChanged` используется для уведомления клиентов, как правило, привязка клиентов о том, что значение свойства изменилось. Если идет имплементация интерфейса `INotifyPropertyChanged`, то необходимо определить `event Property Changed` и отправлять его каждый раз, когда значение измениться.

Когда объект класса изменяет значение свойства, то он через событие `PropertyChanged` извещает систему об изменении свойства. А система обновляет все привязанные объекты. `OnPropertyChanged()` - это **virtual** метод, который позволяет производным типам легко и эффективно обрабатывать события изменения свойств централизованным образом, без необходимости подписываться на само событие.

Если есть привязка к какому-то свойству, то **Binding** также проверяет, реализует ли *binding source* (т.е. объект к свойству которого происходит **binding**), этот интерфейс, и если да, то подписывается на этот самый event.

Поскольку событие представляет делегат, то мы можем его вызывать с помощью метода `Invoke()`, передав в него необходимые значения для параметров.

```C#
public delegate void PropertyCangedEventHandler(object senderm PropertyChangedEventArgs e);
```

```C#
public class PropertyChangedEventArgs : EventArgs
```

Использование `Invoke()`

```C#
public object? Invoke(object? obj, object?[]? Parametrs)
```

`obj` - объект для которого вычисляется метода
`Parametrs` - параметры для выполнения

> **Отличие MVVM от MVP**
> 
> - Для MVVM связывание представления с View Model осуществляется автоматически
> - Для MVP - необходимо программировать
> 
> Ключевое отличие MVVM от MVP является способ взаимодействия между View и View Model / Presentation. В MVP Presenter управляет View, имея ссылку на интерфейс данной View, тогда как в MVVM View отслеживает изменения во ViewModel.

*Пример кода*:

```C#
public class Model : INotifyPropertyChanged 
{
	public event PropertyChangedEventHandler PropertyChanged;
	
	protected virtual void OnPropertyChanged(string proprtyName) 
	{
		PrtopertyChanged?.Invoke(this,
			new PropertyChangeEventArgs(propertyName));
	}
	private double length;
	public double Length 
	{
		get { return lentgth; }
		set 
		{
			length = value;
			OnPropertyChanged("Square");
		}
	}
	private double width;
	public double Width
	{
		get { return width; }
		set 
		{
			width = value;
			OnPropertyChanged("Square");
		}
	}
	private double square;
	public double Square;
	{
		get { return width * length; }
	}
}
```

```XML
<TextBox Width="200" Text="{Binding Path=model.Length, UpdateSourceTrigger=PropertyChanged}" Margin="20"/>
```

```C#
class ViewModel 
{
	public Model model { get; set; }
	public ViewModel() 
	{
		model = new Model();
	}
}
```

```C#
public partial class MainWindow : Window 
{
	public MainWindow() 
	{
		InitializeComponent();
		DataContext = new ViewModel();
	}
}
```

Для взаимодействия пользователя с приложениями в MVVM используются команды. Это не значит, что вовсе не можем использовать события и событийную модель, однако везде, где возможно вместо событий следует использовать команды:

Необходимо создать класс, который реализует два метода:

-  CanExecute
-  Execute

Событие CanExecuteChanged вызывается при изменении условий, указывающее, может ли команда выполняться.

Ключевым является метод Execute. Для его выполнения