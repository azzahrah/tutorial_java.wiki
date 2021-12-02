Studi kasus
```
https://github.com/activej/activej/issues/135
```
```
package io.activej.graphql;

import com.google.gson.Gson;
import com.google.gson.JsonObject;
import graphql.GraphQL;
import graphql.schema.GraphQLSchema;
import graphql.schema.StaticDataFetcher;
import graphql.schema.idl.RuntimeWiring;
import graphql.schema.idl.SchemaGenerator;
import graphql.schema.idl.SchemaParser;
import graphql.schema.idl.TypeDefinitionRegistry;
import io.activej.http.AsyncServlet;
import io.activej.http.HttpMethod;
import io.activej.http.HttpResponse;
import io.activej.http.RoutingServlet;
import io.activej.inject.annotation.Provides;
import io.activej.launchers.http.HttpServerLauncher;

import java.util.Map;

import static graphql.schema.idl.RuntimeWiring.newRuntimeWiring;
import static java.nio.charset.StandardCharsets.UTF_8;

public class HelloWorldGraphQL extends HttpServerLauncher {

    public static final Gson GSON = new Gson();

    public static final String HELLO_SCHEMA = "type Query{hello: String}";
    public static final GraphQL HELLO_GRAPH_QL = createHelloGraphQL();

    @Provides
    AsyncServlet servlet() {
        return RoutingServlet.create()
                .map(HttpMethod.GET, "/graphql", request -> {
                    String query = request.getQueryParameter("query");
                    return processQuery(query);
                })
                .map(HttpMethod.POST, "/graphql", request -> request.loadBody()
                        .map(body -> {
                            String bodyString = body.getString(UTF_8);
                            JsonObject jsonObject = GSON.fromJson(bodyString, JsonObject.class);
                            String query = jsonObject.get("query").getAsString();
                            return processQuery(query);
                        }));
    }

    private HttpResponse processQuery(String query) {
        Map<String, Object> result = HELLO_GRAPH_QL.execute(query).toSpecification();

        return HttpResponse.ok200()
                .withJson(GSON.toJson(result));
    }

    private static GraphQL createHelloGraphQL() {
        RuntimeWiring runtimeWiring = newRuntimeWiring()
                .type("Query", builder -> builder.dataFetcher("hello", new StaticDataFetcher("world")))
                .build();

        SchemaParser schemaParser = new SchemaParser();
        TypeDefinitionRegistry typeRegistry = schemaParser.parse(HELLO_SCHEMA);

        SchemaGenerator schemaGenerator = new SchemaGenerator();
        GraphQLSchema graphQLSchema = schemaGenerator.makeExecutableSchema(typeRegistry, runtimeWiring);

        return GraphQL.newGraphQL(graphQLSchema).build();
    }

    public static void main(String[] args) throws Exception {
        new HelloWorldGraphQL().launch(args);
    }

}
```
COntoh kedua
```
package io.activej.graphql;

import com.google.gson.Gson;
import com.google.gson.JsonObject;
import graphql.ExecutionInput;
import graphql.ExecutionResult;
import graphql.GraphQL;
import io.activej.http.*;
import io.activej.inject.annotation.Provides;
import io.activej.promise.Promisable;
import io.activej.promise.Promise;
import org.jetbrains.annotations.NotNull;

import static java.nio.charset.StandardCharsets.UTF_8;

public class GraphQLServlet implements AsyncServlet {
    private final AsyncServlet servlet;

    public GraphQLServlet(Gson gson, GraphQL graphQL) {
        this.servlet = createServlet(gson, graphQL);
    }

    AsyncServlet createServlet(Gson gson, GraphQL graphQL) {
        return RoutingServlet.create()
                .map(HttpMethod.GET, "/*", request -> {
                    String query = request.getQueryParameter("query");

                    return processQuery(graphQL, gson, query);
                })
                .map(HttpMethod.POST, "/*", request -> request.loadBody().then(body -> {
                    String bodyString = body.getString(UTF_8);
                    JsonObject jsonObject = gson.fromJson(bodyString, JsonObject.class);
                    String query = jsonObject.get("query").getAsString();

                    return processQuery(graphQL, gson, query);
                }));
    }

    private static Promise<HttpResponse> processQuery(GraphQL graphQL, Gson gson, String query) {
        ExecutionInput executionInput = ExecutionInput.newExecutionInput().query(query).build();

        return Promise.ofCompletionStage(graphQL.executeAsync(executionInput))
                .map(ExecutionResult::toSpecification)
                .map(result -> HttpResponse.ok200()
                        .withJson(gson.toJson(result)));
    }

    @Override
    public @NotNull Promisable<HttpResponse> serve(@NotNull HttpRequest request) throws Exception {
        return servlet.serve(request);
    }
}
```