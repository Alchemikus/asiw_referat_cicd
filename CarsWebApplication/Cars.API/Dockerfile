FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
WORKDIR /src

COPY Cars.API/Cars.API.csproj Cars.API/
COPY Cars.Application/Cars.Application.csproj Cars.Application/
COPY Cars.Domain/Cars.Domain.csproj Cars.Domain/
COPY Cars.Infrastructure/Cars.Infrastructure.csproj Cars.Infrastructure/
RUN dotnet restore Cars.API/Cars.API.csproj

COPY Cars.API/ Cars.API/
COPY Cars.Application/ Cars.Application/
COPY Cars.Domain/ Cars.Domain/
COPY Cars.Infrastructure/ Cars.Infrastructure/
RUN dotnet publish Cars.API/Cars.API.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app

# curl version is managed by the Debian base image security repository
# DL3008 means that debian (apt) packet doesn't have a fixed version, but it is managed by the security repository
# hadolint ignore=DL3008
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

COPY --from=build /app/publish .

RUN mkdir -p /app/data /app/wwwroot/uploads/cars \
    && chown -R "$APP_UID:$APP_UID" /app/data /app/wwwroot/uploads

# APP_UID is a numeric UID (1654) defined by the official .NET base image
# hadolint ignore=DL3066
USER $APP_UID
EXPOSE 8080
ENV ASPNETCORE_URLS=http://+:8080

ENTRYPOINT ["dotnet", "Cars.API.dll"]
