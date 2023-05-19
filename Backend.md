# Overview
A diagram containing all components of the backend can be found on the [home page](https://github.com/OmengU/ToDoApplication/wiki#architecturestructure-of-the-project). The explanation of each component can be found on this page.

The backend was created in [Asp.net Core](https://learn.microsoft.com/en-us/aspnet/core/web-api/?WT.mc_id=dotnet-35129-website&view=aspnetcore-7.0). Asp.net Core is a open-source web framework developed by Microsoft that is widely used to create HTTP-APIs and other backend project. The structure of a Asp.net project can vary, but in the case of this project, the backend consists of Models, Migrations, a Repository, a Context and a controller. Asp.net Core also provides an [ORM](https://en.wikipedia.org/w/index.php?title=Object%E2%80%93relational_mapping&useskin=vector) called [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/)

# Models

A model is a class that is used to represent a row in the database. It is used to define the columns of the database including special information such as defining the primary key. The model is also the basis of Migrations, which is a feature provided by EF Core that allows the developer to save/apply a new Database schema if changes are made to the Model.

The main model of this project looks like this:
```c#
public class ToDo
    {
        [Key]
        [DatabaseGenerated(DatabaseGeneratedOption.Identity)]
        public Guid Id { get; set; }
        public string Title { get; set; }
        public string Content { get; set; }
        public bool IsCompleted { get; set; }
        public DateTime CreationDate { get; set; }
    }
```
The first annotation above ID defines the field as the primary key and the second one is used to automatically create a random id for each ToDo.

Additionally the project also includes a Todo DTO. A DTO is a design pattern that is used when only some of the data of a model is needed (For example in a POST endpoint). A DTO includes the same (but not all) of the fields of the corresponding model.
```c#
 public class ToDoDto
    {
        [Required(ErrorMessage = "Title is required")]
        public string Title { get; set; }
        
        [Required(ErrorMessage = "Content is required")]
        public string Content { get; set; }
    }
```
The annotation mark the fields as required.

# DBContext / Program.cs
The DBContext is a component provided by EF Core the manages the connection between the application and the database (in this case PostgreSQL). The DbContext encapsulates the connection to the database, tracks changes to entities, and handles the mapping between database tables and entity classes. It is responsible for managing the object-relational mapping and facilitating database operations, such as querying, inserting, updating, and deleting data.
```c#
public class ToDoManagementDbContext : DbContext
    {
        public ToDoManagementDbContext(DbContextOptions<ToDoManagementDbContext> options) : base(options) { }
        public DbSet<ToDo> ToDos { get; set; }
        protected override void OnConfiguring(DbContextOptionsBuilder optionsBuilder)
        {
            optionsBuilder.UseExceptionProcessor();
        }
    }
```
The ToDos are represented (stored) in a DbSet. The connection string to the database is stored in appsettings.json:
```json
"ConnectionStrings": {
    "ToDoManagementDbContextConnection": "Host=localhost;Database=todos;Username=posuser;Password=password;"
  }
```
It. is read in Program.cs, the main file of the project, which is also responsible for registering controllers/repositories.
```c#
string? dbHostString = Environment.GetEnvironmentVariable("db_host_string");

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.

builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
builder.Services.AddHealthChecks();


builder.Services.AddScoped<IToDoRepository, ToDoRepository>();
builder.Services.AddDbContext<ToDoManagementDbContext>(options =>
{
    string? connectionString = dbHostString != null ? dbHostString : builder.Configuration["ConnectionStrings:ToDoManagementDbContextConnection"];
    options.UseNpgsql(connectionString);
});
```

## Repository

A repository is used to interact (work with) the database (context). (**Note:** Endpoints are not implemented in a repository. This is a controller's job. A repository merely provides functions, that the controller can use, so that the controller doesn't have to interact with the database (context) directly). A repository must first be defined as an interface (which is used by the controller), that can then be implemented.
```c#
public interface IToDoRepository
    {
        Task<ToDo> CreateToDo(ToDoDto dto);
        Task<ToDo> GetByID(Guid id);
        Task<ToDo> SetCompleted (Guid id);
        Task<ToDo> ChangeData (Guid id, ToDoDto dto);
        Task<IEnumerable<ToDo>> GetAll();
        Task DeleteToDo(Guid id);
    }
```
The implementation of each function is rather simple and mostly consists of adding/calling data from the context. Therefore this documentation will only include three functions as the others are rather similar in their implementation and only vary slightly.

## Functions:
### Create ToDo
```c#
public async Task<ToDo> CreateToDo(ToDoDto dto)
        {
            ToDo toDo = new ToDo()
            {
                Title = dto.Title,
                Content = dto.Content,
                IsCompleted = false,
                CreationDate = DateTime.Now.ToUniversalTime(),
            };
            _context.ToDos.Add(toDo);
            await _context.SaveChangesAsync();
            return toDo;
        }
```
The CreateToDo() function takes in a ToDoDto and sets the values of a new ToDo correspondingly. IsCompleted is set to false and the CreationDate is set to the current time converted to UTC(Universal Standard Time) as this is required by the database.

### GetAll
```c#
public async Task<IEnumerable<ToDo>> GetAll() => await _context.ToDos.OrderByDescending(t => t.CreationDate).ToListAsync();
```
The GetAll() function returns all ToDos ordered by CreationDate.

### ChangeData
```c#
public async Task<ToDo> ChangeData(Guid id, ToDoDto dto)
        {
            ToDo newToDo = await _context.ToDos.FirstOrDefaultAsync(p => p.Id == id);

            if (newToDo != null)
            {
                newToDo.Title = dto.Title;
                newToDo.Content = dto.Content;

                await _context.SaveChangesAsync();
                return newToDo;
            }
            return null;
        }
```
The ChangeData() function takes in an ID and a ToDoDto. it first searches for the desired ToDo using the ID and then changes the values of the ToDo if the ToDo is found.

# Controller
The controller contains all API-Endpoints and uses a repository to interact with the database (context). The following section will included all endpoints (mostly) without explanations as they are all rather simple.
## Endpoints
### GET Endpoints
#### GetAllToDos
```c#
[HttpGet]
 public async Task<ActionResult<ToDo>> GetAllToDos()
{
     try
     {
       var result = await _repository.GetAll();
       return Ok(result);
     }
     catch (Exception ex)
     {
        return BadRequest(ex.Message);
     }
```
#### GetToDosById
```c#
[HttpGet("{id}")]
public async Task<ActionResult<ToDo>> GetToDosById(Guid id)
{
    try
    {
        var result = await _repository.GetByID(id);
        return Ok(result);
    }
    catch (Exception ex)
    {
        return BadRequest(ex.Message);
    }
}
```
### Post Endpoint
```c#
[HttpPost]
public async Task<ActionResult<ToDo>> CreateToDo([FromBody]ToDoDto dto)
{
    if (!ModelState.IsValid)
    {
        return BadRequest(ModelState);
    }
    try
                 ToDo toto = await _repository.CreateToDo(dto);
        return Ok(toto);
    }catch (Exception ex)
    {
        return BadRequest(ex.Message);
    }
}
```
### DELETE Endpoint
```c#
[HttpDelete("{id}")]
public async Task<ActionResult<ToDo>> Delete(Guid id)
{
    try
    {
        await _repository.DeleteToDo(id);
        return NoContent();
    }catch (Exception ex)
    {
        return BadRequest(ex.Message);
    }
}
```
### PATCH Endpoints
PATCH was used instead of PUT, because both endpoints a partial change of data, not full one. So PATCH is the better option.
#### SetCompleted
```c#
[HttpPatch("{id}/complete")]
public async Task<ActionResult<ToDo>> SetCompleted (Guid id)
{
    try
    {
        var todo = await _repository.SetCompleted(id);
        if(todo == null)
        {
            return NotFound();
        }
        await _repository.SetCompleted(id);
        return Ok(todo);
    }catch (Exception ex)
    {
        return BadRequest(ex.Message);
    }
}
```
/completed is needed, because there are two PATCH endpoints using ID.
#### ChangeData
```c#
[HttpPatch("{id}")]
public async Task<ActionResult<ToDo>> ChangeData(Guid id, [FromBody] ToDoDto dto)
{
    try
    {
        var todo = await _repository.ChangeData(id, dto);
        if (todo == null)
        {
            return NotFound();
        }
        return Ok(todo);
    }
    catch (Exception ex)
    {
        return BadRequest(ex.Message);
    }
}
```
### Health Endpoint
In addition to the previous endpoints, the Application also includes a health endpoint that returns **Healthy** if it can be reached without problem. It is included to satisfy demands in the exercise description of the school assignment. It is created in Program.cs.
```c#
builder.Services.AddHealthChecks();
app.MapHealthChecks("/healthz");
```