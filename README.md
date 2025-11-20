# Collectibles-Check-your-Price-Today-

import React, { useState, useRef } from 'react';
import { Camera, DollarSign, Search, AlertCircle, X } from 'lucide-react';

export default function CollectiblePriceChecker() {
  const [image, setImage] = useState(null);
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState(null);
  const [error, setError] = useState(null);
  const fileInputRef = useRef(null);

  const handleImageUpload = (e) => {
    const file = e.target.files[0];
    if (file) {
      const reader = new FileReader();
      reader.onloadend = () => {
        setImage(reader.result);
        setResult(null);
        setError(null);
      };
      reader.readAsDataURL(file);
    }
  };

  const analyzeCollectible = async () => {
    if (!image) return;

    setLoading(true);
    setError(null);
    setResult(null);

    try {
      // First, identify the item using Claude's vision
      const identifyResponse = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          model: 'claude-sonnet-4-20250514',
          max_tokens: 1000,
          messages: [{
            role: 'user',
            content: [
              {
                type: 'image',
                source: {
                  type: 'base64',
                  media_type: 'image/jpeg',
                  data: image.split(',')[1]
                }
              },
              {
                type: 'text',
                text: `Identify this collectible item as specifically as possible. Include:
- Item type (trading card, coin, stamp, toy, comic, etc.)
- Brand/manufacturer
- Specific name/title
- Year/edition if visible
- Condition notes if apparent
- Any unique identifiers (card number, mint mark, etc.)

Be concise but specific. If you cannot identify it clearly, say so.`
              }
            ]
          }]
        })
      });

      const identifyData = await identifyResponse.json();
      const identification = identifyData.content[0].text;

      // Now search for pricing information
      const priceResponse = await fetch('https://api.anthropic.com/v1/messages', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          model: 'claude-sonnet-4-20250514',
          max_tokens: 1000,
          messages: [{
            role: 'user',
            content: `I have identified this collectible: ${identification}

Please search for current market prices and provide:
1. Estimated value range
2. Where this information comes from
3. Factors affecting value
4. Brief market notes

Format as JSON with keys: itemName, valueRange, source, factors, notes`
          }],
          tools: [{
            type: 'web_search_20250305',
            name: 'web_search'
          }]
        })
      });

      const priceData = await priceResponse.json();
      
      // Extract text from all content blocks
      let priceInfo = '';
      for (const block of priceData.content) {
        if (block.type === 'text') {
          priceInfo += block.text + '\n';
        }
      }

      // Try to parse as JSON, or use as plain text
      let parsedResult;
      try {
        const jsonMatch = priceInfo.match(/\{[\s\S]*\}/);
        if (jsonMatch) {
          parsedResult = JSON.parse(jsonMatch[0]);
        } else {
          parsedResult = {
            itemName: identification,
            rawInfo: priceInfo
          };
        }
      } catch {
        parsedResult = {
          itemName: identification,
          rawInfo: priceInfo
        };
      }

      setResult(parsedResult);
    } catch (err) {
      setError('Failed to analyze the collectible. Please try again.');
      console.error(err);
    } finally {
      setLoading(false);
    }
  };

  const reset = () => {
    setImage(null);
    setResult(null);
    setError(null);
    if (fileInputRef.current) {
      fileInputRef.current.value = '';
    }
  };

  return (
    <div className="min-h-screen bg-gradient-to-br from-purple-50 to-blue-50 p-4">
      <div className="max-w-2xl mx-auto">
        <div className="bg-white rounded-2xl shadow-xl p-8">
          <div className="text-center mb-8">
            <div className="inline-flex items-center justify-center w-16 h-16 bg-purple-100 rounded-full mb-4">
              <DollarSign className="w-8 h-8 text-purple-600" />
            </div>
            <h1 className="text-3xl font-bold text-gray-900 mb-2">
              Collectible Price Checker
            </h1>
            <p className="text-gray-600">
              Upload a photo of your collectible to get an estimated value
            </p>
          </div>

          {!image ? (
            <div className="border-2 border-dashed border-gray-300 rounded-xl p-12 text-center hover:border-purple-400 transition-colors">
              <Camera className="w-12 h-12 text-gray-400 mx-auto mb-4" />
              <p className="text-gray-600 mb-4">
                Take or upload a photo of your collectible
              </p>
              <input
                ref={fileInputRef}
                type="file"
                accept="image/*"
                onChange={handleImageUpload}
                className="hidden"
                id="image-upload"
              />
              <label
                htmlFor="image-upload"
                className="inline-block bg-purple-600 text-white px-6 py-3 rounded-lg font-semibold cursor-pointer hover:bg-purple-700 transition-colors"
              >
                Choose Photo
              </label>
            </div>
          ) : (
            <div className="space-y-6">
              <div className="relative">
                <img
                  src={image}
                  alt="Collectible"
                  className="w-full rounded-xl shadow-lg"
                />
                <button
                  onClick={reset}
                  className="absolute top-4 right-4 bg-white rounded-full p-2 shadow-lg hover:bg-gray-100 transition-colors"
                >
                  <X className="w-5 h-5 text-gray-700" />
                </button>
              </div>

              {!result && !loading && (
                <button
                  onClick={analyzeCollectible}
                  className="w-full bg-purple-600 text-white py-4 rounded-xl font-semibold hover:bg-purple-700 transition-colors flex items-center justify-center gap-2"
                >
                  <Search className="w-5 h-5" />
                  Analyze & Get Price
                </button>
              )}

              {loading && (
                <div className="text-center py-8">
                  <div className="inline-block animate-spin rounded-full h-12 w-12 border-4 border-purple-200 border-t-purple-600 mb-4"></div>
                  <p className="text-gray-600">
                    Identifying and searching for prices...
                  </p>
                </div>
              )}

              {error && (
                <div className="bg-red-50 border border-red-200 rounded-xl p-4 flex items-start gap-3">
                  <AlertCircle className="w-5 h-5 text-red-600 flex-shrink-0 mt-0.5" />
                  <p className="text-red-800">{error}</p>
                </div>
              )}

              {result && (
                <div className="bg-gradient-to-br from-purple-50 to-blue-50 rounded-xl p-6 space-y-4">
                  <h2 className="text-xl font-bold text-gray-900">
                    {result.itemName}
                  </h2>

                  {result.valueRange && (
                    <div className="bg-white rounded-lg p-4">
                      <p className="text-sm text-gray-600 mb-1">Estimated Value</p>
                      <p className="text-2xl font-bold text-purple-600">
                        {result.valueRange}
                      </p>
                    </div>
                  )}

                  {result.source && (
                    <div>
                      <p className="text-sm font-semibold text-gray-700 mb-1">
                        Source
                      </p>
                      <p className="text-gray-600">{result.source}</p>
                    </div>
                  )}

                  {result.factors && (
                    <div>
                      <p className="text-sm font-semibold text-gray-700 mb-1">
                        Value Factors
                      </p>
                      <p className="text-gray-600">{result.factors}</p>
                    </div>
                  )}

                  {result.notes && (
                    <div>
                      <p className="text-sm font-semibold text-gray-700 mb-1">
                        Market Notes
                      </p>
                      <p className="text-gray-600">{result.notes}</p>
                    </div>
                  )}

                  {result.rawInfo && !result.valueRange && (
                    <div>
                      <p className="text-sm font-semibold text-gray-700 mb-2">
                        Price Information
                      </p>
                      <p className="text-gray-600 whitespace-pre-line">
                        {result.rawInfo}
                      </p>
                    </div>
                  )}

                  <button
                    onClick={reset}
                    className="w-full bg-white text-purple-600 py-3 rounded-lg font-semibold hover:bg-gray-50 transition-colors border border-purple-200"
                  >
                    Check Another Item
                  </button>
                </div>
              )}
            </div>
          )}

          <div className="mt-8 pt-6 border-t border-gray-200">
            <p className="text-xs text-gray-500 text-center">
              Prices are estimates based on current market data. Actual value may vary based on condition, authenticity, and market demand. Always consult with professional appraisers for valuable items.
            </p>
          </div>
        </div>
      </div>
    </div>
  );
}
