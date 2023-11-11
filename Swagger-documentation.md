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
    Code can not be empty`,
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

