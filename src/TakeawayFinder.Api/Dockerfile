FROM mcr.microsoft.com/dotnet/aspnet:11.0-alpine AS base
USER $APP_UID
WORKDIR /app

FROM mcr.microsoft.com/dotnet/sdk:11.0 AS build
ARG BUILD_CONFIGURATION=Release
WORKDIR /src
COPY ["Directory.Packages.props", "."]
COPY ["src/TakeawayFinder.Api/TakeawayFinder.Api.csproj", "TakeawayFinder.Api/"]
COPY ["src/TakeawayFinder.Models/TakeawayFinder.Models.csproj", "TakeawayFinder.Models/"]
RUN dotnet restore "TakeawayFinder.Api/TakeawayFinder.Api.csproj"
COPY ["src/TakeawayFinder.Api/", "TakeawayFinder.Api/"]
COPY ["src/TakeawayFinder.Models/", "TakeawayFinder.Models/"]
RUN dotnet publish "TakeawayFinder.Api/TakeawayFinder.Api.csproj" -c $BUILD_CONFIGURATION -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .

EXPOSE 8080

ENTRYPOINT ["dotnet", "TakeawayFinder.Api.dll"]
