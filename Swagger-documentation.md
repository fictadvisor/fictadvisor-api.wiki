## Introduction 

**What is Swagger?**
 
Swagger is an open-source framework that allows developers to design, build, document, and consume RESTful web services. It simplifies the process of designing and documenting APIs for web applications. The Swagger framework includes a set of tools that help developers define the structure of their APIs in a standard format, generate documentation automatically.

**Why do we need Swagger documentation?**

* **Developer Experience**: First and foremost, Swagger generates **interactive and human-readable** documentation for our API. This documentation is automatically generated from file and provides a clear and structured overview of the API's resources, operations, parameters, request/response formats, and more. This makes it easier for developers (**especially for front-end developers**) to understand how to use the API effectively.
* **Communication**: Swagger documentation serves as a clear and shared reference point for developers, testers, product managers, and other stakeholders involved in the API development process. It helps in aligning understanding and expectations among team members.

## Main decorators 

As you know, in NestJS a Swagger documentation is often integrated using decorators. There are several decorators specifically designed for this purpose. Below are some of the main decorators commonly used for Swagger documentation:

### Tags

**@ApiTags(tagName: string)**: This decorator is used at the class level to attach a controller to a specific tag. Tags are useful for organizing and categorizing different API endpoints. **Example**:
```ts
@ApiTags('Groups')
@Controller({
  version: '2',
  path: '/groups',
})
export class GroupController {
  // ...
}
```
### Responses

* **@ApiOkResponse()**: This decorator is used to document successful (HTTP status code 200) responses for an API operation. It is commonly applied to controller methods to provide Swagger with information about the expected response when the operation is successful. **Example**:
```ts
// ...
@ApiOkResponse({
  type: GroupResponse,
})
async update (
  @Param('groupId', GroupByIdPipe) groupId: string,
  @Body() body: UpdateGroupDTO,
) {
  const group = await this.groupService.updateGroup(groupId, body);
  return this.groupMapper.getGroup(group);
}

```

* **@ApiBadRequestResponse**: This decorator is used to used to document a response with HTTP status code 400 (Bad Request). **Example**:
```ts
// ...
@ApiBadRequestResponse({
  description: `\n
  InvalidEntityIdException: 
    Group with such id is not found
        
  InvalidBodyException: 
    Proper name is expected
    Code cannot be empty`,
})
async update (
  @Param('groupId', GroupByIdPipe) groupId: string,
  @Body() body: UpdateGroupDTO,
) {
  const group = await this.groupService.updateGroup(groupId, body);
  return this.groupMapper.getGroup(group);
}
```

* **@ApiUnauthorizedResponse()**: This decorator is used to document a response that indicates unauthorized access (HTTP status code 401). **Example**:
```ts
// ...
@ApiUnauthorizedResponse({
  description: `\n
  UnauthorizedException:
    Unauthorized`,
})
async update (
  @Param('groupId', GroupByIdPipe) groupId: string,
  @Body() body: UpdateGroupDTO,
) {
  const group = await this.groupService.updateGroup(groupId, body);
  return this.groupMapper.getGroup(group);
}
```

* **@ApiForbiddenResponse()**: This decorator is used to document a response that indicates forbidden access (HTTP status code 403). **Example**:
```ts
// ...
@ApiForbiddenResponse({
  description: `\n
  NoPermissionException: 
    You do not have permission to perform this action`,
  })
async update (
  @Param('groupId', GroupByIdPipe) groupId: string,
  @Body() body: UpdateGroupDTO,
) {
  const group = await this.groupService.updateGroup(groupId, body);
  return this.groupMapper.getGroup(group);
}
```

### Auth

* **@ApiBearerAuth()**: This decorator is used to specify that an operation requires authentication using **a bearer token**. It is applied at the method or class level. **Example**:
```ts
@ApiBearerAuth()
// ...
async update (
  @Param('groupId', GroupByIdPipe) groupId: string,
  @Body() body: UpdateGroupDTO,
) {
  const group = await this.groupService.updateGroup(groupId, body);
  return this.groupMapper.getGroup(group);
}
```

* **@ApiBasicAuth()**: This decorator is used to document that a specific API endpoint requires Basic Authentication. Basic Authentication involves including a username and password in the request headers. **Example**: 
```ts
@ApiBasicAuth()
// ...
@Post('/login')
async login (@Request() req) {
  return this.authService.login(req.user);
}
```
### Params

**@ApiParam()**: This decorator is used to document parameters for a specific API endpoint. It is applied to method parameters and provides information about the expected parameters, such as their name, description, type, and whether they are required. **Example**: 
```ts
// ...
@ApiParam({
  name: 'groupId',
  required: true,
  description: 'Id of the group to update',
})
async update (
  @Param('groupId', GroupByIdPipe) groupId: string,
  @Body() body: UpdateGroupDTO,
) {
  const group = await this.groupService.updateGroup(groupId, body);
  return this.groupMapper.getGroup(group);
}
```

### Query 

**@ApiQuery()**: This decorator is used to document query parameters for a specific API endpoint. It is applied to method parameters and provides information about the expected query parameters, such as their name, description, type, and whether they are required. **Example**: 
```ts
// ...
@ApiQuery({
  name: 'week',
  required: false,
})
// ...
async getGeneralEvents (
  @Param('groupId', GroupByIdPipe) id: string,
  @Query('week') week: number,
  @Query(EventFiltrationPipe) query: GeneralEventFiltrationDTO,
) {
  const result = await this.scheduleService.getGeneralGroupEventsWrapper(
    id,
    week,
    query,
  );
  return {
    events: this.scheduleMapper.getEvents(result.events),
    week: result.week,
    startTime: result.startTime,
  };
}
```

### Properties 

**@ApiPropery**(): This decorator provides information about the property, such as its type, description, and any additional details relevant for Swagger documentation. **Example**: 
```ts
export class CreateGrantDTO {
  @ApiProperty({
    description: 'A string that specifies the permission itself',
  })
  @IsNotEmpty(validationOptionsMsg('Permission cannot be empty'))
    permission: string;

  @ApiPropertyOptional({
    description: 'Established right or not',
    default: true,
  })
  @IsBoolean(validationOptionsMsg('Set is not a boolean'))
  @IsOptional()
    set?: boolean;
}
```

## Placement of decorators in controllers

Our style has strict rules for placing decorators in controllers (**I strongly recommend you to follow these theses**)

1. Your controller should start with `@ApiTags(tagName: string)` with `@Controller` + exporting class.
2. Then you are describing particular endpoint. The first decorator in your endpoint should be `Auth decorator`, for instance, `@ApiBearerAuth()` or `@ApiBasicAuth()`.
3. After that, you should add `@ApiOkResponse({ type: ...Response })`, where `...Response` is our **response**. 
4. Afterwards, you should add `@ApiBadRequestResponse()` + `@ApiUnauthorizedResponse` + `@ApiForbiddenResponse` with error description (**Nota Bene** you MUST use our error description style).
5. Subsequently, you should add custom `@ApiEndpoint()` with both **summary** and **permission**.
6. Eventually, you should add decorator that defines a route that handles HTTP method (e.g. `@Post`).

## Description of errors

Firstly, you should understand what type of error you are describing. For example, in `@ApiUnauthorizedResponse()` you should add this description : 
```
description: `\n
  UnauthorizedException:
    Unauthorized`,
```
If you describe `@ApiBadRequestResponse()`, thus you need to look at **services** and **dtos**. When you describe your custom error, you 
should follow these rules: 

* Your error should be **short** without using unnecessary words.
* Your error should be **informative**.
* You should use templates e.g. `Discipline id cannot be empty`; `Discipline type must be an enum`; `Contact with such name is not found` etc...

## Swagger structure on the web page

![image](https://github.com/fictadvisor/fictadvisor-api/assets/71943754/c187ea0f-300a-496c-97e5-4eaacc692cb4)
![image](https://github.com/fictadvisor/fictadvisor-api/assets/71943754/2b1cdf72-25c2-4b4a-9cef-b787ce914723)
![image](https://github.com/fictadvisor/fictadvisor-api/assets/71943754/cde82733-0f16-444b-aea5-5eba98c45410)

## Describing fields and adding default values

When you describe fields, for example, in dtos, you should use appropriate words, tell the essence of this field, but not to repeat the name of the field. **Example**: 
* You have ForgotPasswordDTO with `email` field. You should understand when, why and where this field is used. 

   * **Wrong description**: `Email of the user`;
   * **Great description**: `Email address of the user for whom you want to initiate the password reset procedure`.
* You have `resetPassword` endpoint with `token` param. 

   * **Wrong description**: `A reset token`;
   * **Great description**: `A password reset token that is generated and sent to the user's email address`.

When you describe default values in **dtos**, you should follow the database (if the database has default value, also `NULL`). Thus, you should add the default value from the database to your dto. **Nota bene** this value MUST be optional. For instance, you have `QuerySemesterDTO` with `year?` and `semester?` fields. In the database they have default value `NULL` => you should add in `@ApiPropertyOptional()` `default: null,` both for `year?` and `semester?`

When you describe default values in **responses**, you should use `@ApiProperty()`, not `@ApiPropertyOptional()`. If the field is **optional** => it is **default** in response. For example, you have `CaptainResponse` with optional field `telegramId?` => you should add in `@ApiProperty()` `default: null,` for `telegramId?`