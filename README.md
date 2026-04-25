name: Build Cricket APK
on: [push]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - uses: subosito/flutter-action@v2
        with:
          flutter-version: '3.22.0'
          channel: 'stable'
          
      - name: Create Flutter Project
        run: flutter create.
        
      - name: Add HTTP Package
        run: flutter pub add http
        
      - name: Write Main App
        run: |
          cat > lib/main.dart << 'EOF'
          import 'package:flutter/material.dart';
          import 'package:http/http.dart' as http;
          import 'dart:convert';
          
          void main() => runApp(MaterialApp(
            debugShowCheckedModeBanner: false,
            home: MalikFantasyApp()
          ));
          
          class MalikFantasyApp extends StatefulWidget {
            @override
            _MalikFantasyAppState createState() => _MalikFantasyAppState();
          }
          
          class _MalikFantasyAppState extends State<MalikFantasyApp> {
            List matches = [];
            bool loading = true;
          
            @override
            void initState() {
              super.initState();
              getLiveMatches();
            }
          
            getLiveMatches() async {
              try {
                var res = await http.get(
                  Uri.parse('https://cricbuzz-cricket.p.rapidapi.com/matches/v1/live'),
                  headers: {
                    'X-RapidAPI-Key': 'e51d2f1c7amshb8d2b5e6b4c4e1ap1a1a1ajsn4b8e3b3b',
                    'X-RapidAPI-Host': 'cricbuzz-cricket.p.rapidapi.com'
                  }
                );
                setState(() {
                  matches = json.decode(res.body)['typeMatches']?? [];
                  loading = false;
                });
              } catch (e) {
                setState(() => loading = false);
              }
            }
          
            @override
            Widget build(BuildContext context) {
              return Scaffold(
                appBar: AppBar(
                  title: Text('🏏 Malik Nouman Fantasy'),
                  backgroundColor: Colors.green[800],
                ),
                body: loading 
            ? Center(child: CircularProgressIndicator(color: Colors.green))
                : matches.isEmpty 
            ? Center(child: Text('No Live Matches Right Now'))
                : RefreshIndicator(
                    onRefresh: getLiveMatches,
                    child: ListView.builder(
                      itemCount: matches.length,
                      itemBuilder: (context, i) {
                        var match = matches[i];
                        return Card(
                          margin: EdgeInsets.all(8),
                          child: ListTile(
                            leading: Icon(Icons.sports_cricket, color: Colors.green),
                            title: Text(match['matchType']?? 'Live Match'),
                            subtitle: Text('Pull to Refresh'),
                          ),
                        );
                      },
                    ),
                  ),
                floatingActionButton: FloatingActionButton(
                  onPressed: getLiveMatches,
                  backgroundColor: Colors.green[800],
                  child: Icon(Icons.refresh),
                ),
              );
            }
          }
          EOF
          
      - name: Build APK
        run: flutter build apk --release
        
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: MalikNoumanFantasy-APK
          path: build/app/outputs/flutter-apk/app-release.apk
