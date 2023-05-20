# Overview
frontend_WPF is a **desktop client**. As the name implies, it uses [WPF](https://learn.microsoft.com/en-us/dotnet/desktop/wpf/overview/?view=netdesktop-7.0). WPF allows the developer to easily create Desktop applications with **C#**. The client is divided into four distinct parts. The first is the **MainWindox.xaml** file, which is used for markup. The second is **MainWindow.xaml.cs**, which is the main C# file, where the modifications to the markup take place. The third is **ToDoList.cs**, which provides all functionality that is needed to communicate with the [backend](https://github.com/OmengU/ToDoApplication/wiki/Backend). The last are **ToDo.cs** and **ToDoDto.cs**, which are used to store a ToDo and to pass data to endpoints respectively. They are the (nearly) same as in the backend and will thus not be explained further.
![wpf client](https://github.com/OmengU/ToDoApplication/blob/main/documentation/images/wpf.png)

## MainWindow.xaml

**Mainwindow.xaml** provides the markup for the interface. The Todos are saved in a **Table**, which is located in a **FlowDocumentScrollViewer**:
```xaml
<FlowDocumentScrollViewer Grid.Column="0" Name="flowDocumentReader">
    <FlowDocument>
        <Table Name="todotable">
            <Table.Columns>
                <TableColumn Width="1*">
                </TableColumn>
                <TableColumn Width="4*" />
            </Table.Columns>
            <TableRowGroup Name="group">
            </TableRowGroup>
        </Table>
    </FlowDocument>
</FlowDocumentScrollViewer>
```
The input fields used for the **CRUD-Operations** are located in a **StackPanel**. At the top, there is a section used for adding ToDos. Below that are three **RadioButtons** that allow for the rest of the input fields to be used for all three remaining operations.:
```xaml
<StackPanel Grid.Column="2" Margin="5,0,0,0">
    <Label Content="Title" IsHitTestVisible="False" Opacity="0.5" Foreground="White"/>
    <TextBox x:Name="txtTitle"/>
    <Label Content="Content" IsHitTestVisible="False" Opacity="0.5" Foreground="White"/>
    <TextBox x:Name="txtContent" />
    <Button x:Name="btnAdd" Margin="0,5,0,0" Click="Button_Click">Add Todo</Button>
    <RadioButton GroupName="mode" Name="Delete" Checked="Delete_Checked" Foreground="White">Delete</RadioButton>
    <RadioButton GroupName="mode" Name="Complete" Checked="Completed_Checked" Foreground="White">Set Completed</RadioButton>
    <RadioButton GroupName="mode" Name="Change" Checked="Change_Checked" Foreground="White">Change Data</RadioButton>
    <Label Content="Index" IsHitTestVisible="False" Opacity="0.5" Foreground="White"/>
    <TextBox x:Name="txtIndex" IsEnabled="false"/>
    <Label Content="Title" IsHitTestVisible="False" Opacity="0.5" Foreground="White"/>
    <TextBox x:Name="txtNewTitle" IsEnabled="false" />
    <Label Content="Content" IsHitTestVisible="False" Opacity="0.5" Foreground="White"/>
    <TextBox x:Name="txtNewContent" IsEnabled="false"/>
    <Button x:Name="btnExecute" Margin="0,5,0,0" Click="Execute_Click">Execute</Button>
</StackPanel>
```

# Mainwindow.xaml.cs

The main purpose of **MainWindow.xaml.cs** is styling of the markup components and modifying the **ToDo Table**. For this purpose it contains several functions and an **ToDoList** instance:

The first function is the **addRow** function, which adds a row to the table:
```c#
public void addRow(string title,  string content, bool isCompleted, TableRowGroup rowGroup)
        {
            TableRow newRow = new TableRow();
            rowGroup.Rows.Add(newRow);

            String add = isCompleted ? "✅ " : "";

            TableCell titleCell = new TableCell(new Paragraph(new Run(add+title)));
            TableCell contentCell = new TableCell(new Paragraph(new Run(content)));

            titleCell.Padding = new Thickness(8);
            contentCell.Padding = new Thickness(8);
            titleCell.BorderThickness= new Thickness(1);
            titleCell.BorderBrush = border;
            contentCell.BorderThickness= new Thickness(1);
            contentCell.BorderBrush= border;

            if (isCompleted)
            {
                titleCell.Foreground = new SolidColorBrush(Colors.White);
                contentCell.Foreground = new SolidColorBrush(Colors.White);
            }

            newRow.Cells.Add(titleCell);
            newRow.Cells.Add(contentCell);

            if (isCompleted) newRow.Background = secondary;
        }
```
This function is called in the **drawTable** function, which is used to initialize the **ToDoList** and to add the existing ToDos to the table:
```c#
        public async void drawTable()
        {
            await todos.initialize();

            Table todoTable = flowdoc.FindName("todotable") as Table;
            TableRowGroup rowGroup = todoTable.FindName("group") as TableRowGroup;
            rowGroup.Rows.Clear();
            foreach(ToDo todo in todos.Todos)
            {
                addRow(todo.Title, todo.Content, todo.IsCompleted, rowGroup);
            }
        }
```
It also contains **EventHandlers** for the other **CRUD-Operations**(The functions themselves are located in **ToDoList.cs**).

Example (POST):
```c#
private async void Button_Click(object sender, RoutedEventArgs e)
{
    await todos.add(txtTitle.Text, txtContent.Text);
    drawTable();
}
```
**drawTable()** is called afterwords in order to update the table with the new data.

# ToDoList.cs

**ToDoList.cs** provides a class that stores ToDos locally. It also provides functions which communicate with the backend. For each CRUD-Operation there are two functions. One communicating with the backend directly:

Example (POST):
```c#
static async Task<ToDo> createToDo(ToDoDto dto)
        {
            using var client = new HttpClient();
            var jsonBody = JsonConvert.SerializeObject(dto);

            try
            {
                var response = await client.PostAsync("http://localhost:5161/api/todo", new StringContent(jsonBody, Encoding.UTF8, "application/json"));
                response.EnsureSuccessStatusCode();
                var responseJson = await response.Content.ReadAsStringAsync();
                return JsonConvert.DeserializeObject<ToDo>(responseJson);
            }
            catch (Exception ex)
            {
                throw new Exception("Error creating todo: " + ex.Message);
            }
}
```
And another one which provides access to the function communicating with the backend:
```c#
public async Task add(string title, string content) 
{
   ToDo toDo = await createToDo(new ToDoDto{ Title = title, Content = content});
}
```
As the structure is the same for the other **CRUD-Operations**, this documentation will only show the POST functions. One major difference to [frontend_lit](https://github.com/OmengU/ToDoApplication/wiki/frontend_lit) is that the user has to enter the **index** (first ToDo in table has index 0, second one 1, ...) of the ToDo they want to **delete/complete/alter**.